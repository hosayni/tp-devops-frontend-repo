pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'VOTRE_DOCKERHUB_USER'
        IMAGE_NAME     = "${DOCKERHUB_USER}/frontend"
        BRANCH_TAG     = "${env.BRANCH_NAME ?: 'main'}".replaceAll('[^a-zA-Z0-9._-]', '-')
        IMAGE_TAG      = "${BRANCH_TAG}-${env.GIT_COMMIT ?: 'local'}"
    }

    stages {
        stage('Validate Static Assets') {
            steps {
                echo 'Validating frontend files...'
                sh 'test -f index.html && test -f nginx.conf && test -f Dockerfile'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image ${IMAGE_NAME}:${IMAGE_TAG}"
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Login Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    echo 'Logging in to Docker Hub'
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    echo "Pushing Docker image ${IMAGE_NAME}:${IMAGE_TAG}"
                    sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"

                    if (env.BRANCH_NAME == 'main' || env.BRANCH_NAME == 'release' || !env.BRANCH_NAME) {
                        sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Cleaning workspace...'
            deleteDir()
        }
        success {
            echo 'Frontend pipeline completed successfully!'
        }
        failure {
            echo 'Frontend pipeline failed!'
        }
    }
}
