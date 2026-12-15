pipeline {
    agent any
    environment {
        AWS_REGION = 'us-east-1'
        AWS_ECR_REPO_FRONTEND = 'three-tier-app-frontend'
        AWS_ECR_REPO_BACKEND  = 'three-tier-app-backend'
        ECR_URI = '580264101424.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }
    stages {
        stage('Clone the Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/abu5872/three-tier-app.git'
            }
        }
        stage('Login to ECR') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'aws-ecr',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
                    sh '''
                        aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
                        aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
                        aws configure set default.region ${AWS_REGION}
                        aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_URI}
                    '''
                }
            }
        }
        stage('Build Docker Images') {
            steps {
                script {
                    env.FRONTEND_TAG = "${ECR_URI}/${AWS_ECR_REPO_FRONTEND}:${IMAGE_TAG}"
                    env.BACKEND_TAG  = "${ECR_URI}/${AWS_ECR_REPO_BACKEND}:${IMAGE_TAG}"
                    sh "docker build -t ${env.BACKEND_TAG} ./backend"
                    sh "docker build -t ${env.FRONTEND_TAG} ./frontend"
                }
            }
        }
        stage('Push Images to ECR') {
            steps {
                sh """
                    docker push ${env.FRONTEND_TAG}
                    docker push ${env.BACKEND_TAG}
                """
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
                    sed -i "s|.*three-tier-app-backend:.*|image: ${env.BACKEND_TAG}|" docker-compose.yml
                    sed -i "s|.*three-tier-app-frontend:.*|image: ${env.FRONTEND_TAG}|" docker-compose.yml
                """
            }
        }
        stage('Run with Docker Compose') {
            steps {
                sh """
                    docker-compose down
                    docker-compose pull
                    docker-compose up -d
                """
            }
        }
    }
    post {
        success { echo "✅ Deployed via AWS ECR" }
        failure { echo "❌ Deployment failed" }
    }
}
