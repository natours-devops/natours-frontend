
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
        skipDefaultCheckout(true)
    }

    triggers {
        githubPush()
    }

    environment {
        AWS_REGION     = 'us-east-1'
        ECR_REGISTRY   = '772097700150.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'natours-frontend'

        SSM_API_BASE_URL_PARAMETER = '/natours/frontend/VITE_API_BASE_URL'
        SSM_MAPBOX_TOKEN_PARAMETER = '/natours/frontend/VITE_MAPBOX_TOKEN'

        GITOPS_REPO = 'https://github.com/natours-devops/helm.git'
        VALUES_FILE = 'charts/natours-frontend/values.yaml'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm

                script {
                    def sha = sh(
                        script: 'git rev-parse --short=12 HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${sha}-${env.BUILD_NUMBER}"
                    env.IMAGE_URI = "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}:${env.IMAGE_TAG}"

                    echo "Building image: ${env.IMAGE_URI}"
                }
            }
        }

        stage('Load SSM Parameters and Docker Build') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    set +x

                    VITE_API_BASE_URL=$(aws ssm get-parameter \
                      --region "$AWS_REGION" \
                      --name "$SSM_API_BASE_URL_PARAMETER" \
                      --with-decryption \
                      --query 'Parameter.Value' \
                      --output text)

                    VITE_MAPBOX_TOKEN=$(aws ssm get-parameter \
                      --region "$AWS_REGION" \
                      --name "$SSM_MAPBOX_TOKEN_PARAMETER" \
                      --with-decryption \
                      --query 'Parameter.Value' \
                      --output text)

                    if [[ -z "${VITE_API_BASE_URL//[[:space:]]/}" ]]; then
                        echo "API base URL must not be empty" >&2
                        exit 1
                    fi

                    if [[ "$VITE_MAPBOX_TOKEN" != pk.* ]]; then
                        echo "Mapbox token must be a public (pk.) token" >&2
                        exit 1
                    fi

                    docker build \
                      --build-arg VITE_API_BASE_URL="$VITE_API_BASE_URL" \
                      --build-arg VITE_MAPBOX_TOKEN="$VITE_MAPBOX_TOKEN" \
                      -t "$IMAGE_URI" .
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy image \
                      --exit-code 0 \   
                      --severity CRITICAL \ 
                      --ignore-unfixed \
                      --no-progress \
                      "$IMAGE_URI"
                '''
            }
            
            // use  "--exit-code 1" in actual production
            
        }

        stage('Login to Amazon ECR') {
            steps {
                sh '''#!/bin/bash
                    set -euo pipefail
                    set +x

                    aws ecr get-login-password \
                      --region "$AWS_REGION" |
                    docker login \
                      --username AWS \
                      --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push "$IMAGE_URI"
                '''
            }
        }

        stage('Update GitOps Repository') {
            steps {
                withCredentials([
                    gitUsernamePassword(
                        credentialsId: 'natours-gitops-write'
                    )
                ]) {
                    dir('gitops') {
                        sh '''#!/bin/bash
                            set -euo pipefail
                            set +x

                            git clone --branch main \
                              "$GITOPS_REPO" .

                            git config user.name "natours-jenkins"
                            git config user.email "jenkins@natours.local"

                            test -f "$VALUES_FILE"

                            yq -i \
                              '.image.tag = strenv(IMAGE_TAG)' \
                              "$VALUES_FILE"

                            git add "$VALUES_FILE"

                            if git diff --cached --quiet; then
                                echo "GitOps image tag already updated"
                                exit 0
                            fi

                            git commit -m \
                              "ci: update frontend image to ${IMAGE_TAG}"

                            git pull --rebase origin main
                            git push origin HEAD:main

                            echo "Frontend GitOps repository updated!"
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Frontend CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Frontend CI/CD pipeline failed. Check Jenkins console output.'
        }

        always {
            script {
                if (env.IMAGE_URI?.trim()) {
                    sh 'docker rmi "$IMAGE_URI" || true'
                }
            }

            deleteDir()
        }
    }
}
