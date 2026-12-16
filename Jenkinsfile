pipeline {
    agent any

    environment {
        GHCR_USERNAME = 'abu5872'
        GHCR_CREDENTIALS_ID = 'ghcr'
        FRONTEND_IMAGE = "ghcr.io/${GHCR_USERNAME}/three-tier-app-frontend"
        BACKEND_IMAGE  = "ghcr.io/${GHCR_USERNAME}/three-tier-app-backend"
    }

    stages {
        stage('Clone the Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/abu5872/three-tier-app.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                script {
                    def tag = "${BUILD_NUMBER}"
                    env.FRONTEND_TAG = "${FRONTEND_IMAGE}:${tag}"
                    env.BACKEND_TAG  = "${BACKEND_IMAGE}:${tag}"
                    sh "docker build -t ${env.BACKEND_TAG} ./backend"
                    sh "docker build -t ${env.FRONTEND_TAG} ./frontend"
                }
            }
        }

        stage('Push to GHCR') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${GHCR_CREDENTIALS_ID}",
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh """
                        echo \$GHCR_TOKEN | docker login ghcr.io -u \$GHCR_USER --password-stdin
                        docker push ${env.BACKEND_TAG}
                        docker push ${env.FRONTEND_TAG}
                    """
                }
            }
        }

        stage('Clean up after push') {
            steps {
                sh """
                    docker rmi -f ${env.FRONTEND_TAG} || true
                    docker rmi -f ${env.BACKEND_TAG} || true
                """
            }
        }

        stage('Update docker-compose.yml') {
            steps {
                sh """
                    sed -i 's|image: .*three-tier-app-backend:.*|image: ${env.BACKEND_TAG}|' docker-compose.yml
                    sed -i 's|image: .*three-tier-app-frontend:.*|image: ${env.FRONTEND_TAG}|' docker-compose.yml
                """
            }
        }

        stage('Run with Docker Compose') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${GHCR_CREDENTIALS_ID}",
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN'
                )]) {
                    sh """
                        echo \$GHCR_TOKEN | docker login ghcr.io -u \$GHCR_USER --password-stdin
                        docker-compose down
                        docker-compose pull
                        docker-compose up -d
                    """
                }
            }
        }
    }

    post {
        success { echo "✅ Successfully deployed using GHCR images." }
        failure { echo "❌ Deployment failed. Check logs." }
    }
}
