pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
        GHCR_CREDENTIALS_ID      = 'ghcr-credentials1'
        AWS_CREDENTIALS_ID       = 'aws-credentials'
        AWS_REGION               = 'us-east-1'
        AWS_ACCOUNT_ID           = '580264101424'
        ECR_REGISTRY             = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_TAG                = "${env.BRANCH_NAME}-${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Determine Environment') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'dev') {
                        env.COMPOSE_FILE = 'docker-compose.dev.yml'
                    } else if (env.BRANCH_NAME == 'stg') {
                        env.COMPOSE_FILE = 'docker-compose.stg.yml'
                    } else if (env.BRANCH_NAME == 'prod') {
                        env.COMPOSE_FILE = 'docker-compose.prod.yml'
                    } else {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }
                }
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_PASS')]) {
                    sh 'echo $DOCKERHUB_PASS | docker login -u $DOCKERHUB_USER --password-stdin'
                    script { env.DOCKERHUB_USER = "${DOCKERHUB_USER}" }
                }
            }
        }

        stage('GHCR Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${GHCR_CREDENTIALS_ID}",
                    usernameVariable: 'GHCR_USER',
                    passwordVariable: 'GHCR_TOKEN')]) {
                    sh 'echo $GHCR_TOKEN | docker login ghcr.io -u $GHCR_USER --password-stdin'
                    script { env.GHCR_USER = "${GHCR_USER}" }
                }
            }
        }

        stage('ECR Login') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: "${AWS_CREDENTIALS_ID}",
                    accessKeyVariable: 'AWS_ACCESS_KEY_ID',
                    secretKeyVariable: 'AWS_SECRET_ACCESS_KEY']]) {
                    sh '''
                        aws ecr get-login-password --region ${AWS_REGION} | \
                        docker login --username AWS --password-stdin ${ECR_REGISTRY}
                    '''
                }
            }
        }

        stage('Build & Tag Images') {
            steps {
                script {
                    env.FE_DH   = "${DOCKERHUB_USER}/three-tier-frontend:${IMAGE_TAG}"
                    env.BE_DH   = "${DOCKERHUB_USER}/three-tier-backend:${IMAGE_TAG}"
                    env.FE_GHCR = "ghcr.io/${GHCR_USER}/three-tier-frontend:${IMAGE_TAG}"
                    env.BE_GHCR = "ghcr.io/${GHCR_USER}/three-tier-backend:${IMAGE_TAG}"
                    env.FE_ECR  = "${ECR_REGISTRY}/three-tier-frontend:${IMAGE_TAG}"
                    env.BE_ECR  = "${ECR_REGISTRY}/three-tier-backend:${IMAGE_TAG}"

                    sh """
                        docker build -t ${FE_DH} ./frontend
                        docker build -t ${BE_DH} ./backend
                        docker tag ${FE_DH} ${FE_GHCR}
                        docker tag ${FE_DH} ${FE_ECR}
                        docker tag ${BE_DH} ${BE_GHCR}
                        docker tag ${BE_DH} ${BE_ECR}
                    """
                }
            }
        }

        stage('Push to All Registries') {
            steps {
                sh '''
                    docker push ${FE_DH}
                    docker push ${BE_DH}
                    docker push ${FE_GHCR}
                    docker push ${BE_GHCR}
                    docker push ${FE_ECR}
                    docker push ${BE_ECR}
                '''
            }
        }

        stage('Prepare .env') {
            steps {
                script {
                    writeFile file: '.env', text: """FRONTEND_IMAGE=${FE_DH}
BACKEND_IMAGE=${BE_DH}
"""
                }
            }
        }

        stage('Approval (stg/prod)') {
            when {
                anyOf { branch 'stg'; branch 'prod' }
            }
            steps {
                input message: "Deploy to ${BRANCH_NAME} environment?", ok: "Deploy"
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    docker-compose -f ${COMPOSE_FILE} --env-file .env down
                    docker-compose -f ${COMPOSE_FILE} --env-file .env up -d --remove-orphans
                """
            }
        }

        stage('Cleanup') {
            steps {
                sh 'docker rmi ${FE_DH} ${BE_DH} ${FE_GHCR} ${BE_GHCR} ${FE_ECR} ${BE_ECR} || true'
            }
        }
    }

    post {
        success { echo "✅ ${BRANCH_NAME} deployed successfully!" }
        failure { echo "❌ Deployment failed for ${BRANCH_NAME}" }
    }
}
