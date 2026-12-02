pipeline {
    agent any

    environment {
        IMAGE_NAME         = 'demo_ci_site'
        IMAGE_TAG          = "${env.BUILD_NUMBER}"
        DOCKERHUB_CREDS    = credentials('DOCKERHUB_CREDENTIALS')
        TELEGRAM_BOT_TOKEN = credentials('TELEGRAM_TOKEN')
        TELEGRAM_CHAT_ID   = credentials('CHAT_ID')
    }

    stages {
        stage('Build Docker Image') {
            steps {
                sh """
                    docker build --no-cache -t \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} .
                    docker tag \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG} \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:latest
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh """
                    echo "\$DOCKERHUB_CREDS_PSW" | docker login -u "\$DOCKERHUB_CREDS_USR" --password-stdin
                    docker push \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}
                    docker push \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:latest
                    docker logout
                """
            }
        }

        stage('Deploy Website') {
            steps {
                sh """
                    docker stop demo_ci_container || true
                    docker rm demo_ci_container || true
                    docker run -d --name demo_ci_container --restart=always -p 8088:80 \${DOCKERHUB_CREDS_USR}/${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }
    }

    post {
        always {
            script {
                def message = currentBuild.currentResult == 'SUCCESS' ?
                    "✅ Build completed: ${env.JOB_NAME} #${env.BUILD_NUMBER}" :
                    "❌ Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

                sh """
                    curl -s -X POST "https://api.telegram.org/bot\${TELEGRAM_BOT_TOKEN}/sendMessage" \\
                        -d chat_id="\${TELEGRAM_CHAT_ID}" \\
                        -d text="${message}"
                """
            }
        }
    }
}
