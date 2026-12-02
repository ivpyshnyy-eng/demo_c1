pipeline {
    agent any

    environment {
        DOCKERHUB_USER     = 'ivvpd'
        IMAGE_NAME       = 'demo_c1'
        TELEGRAM_BOT_TOKEN = credentials('AAH79x1F64NHX9N_NyAZRYD6QOYE2vQ_WlY')
        TELEGRAM_CHAT_ID   = credentials('9199266311')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def tagLatest = "${DOCKERHUB_USER}/${IMAGE_NAME}:latest"
                    def tagBuild  = "${DOCKERHUB_USER}/${IMAGE_NAME}:${env.BUILD_NUMBER}"

                    docker.build(tagLatest, '.')
                    sh "docker tag ${tagLatest} ${tagBuild}"
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    sh """
                        echo "\$DH_PASS" | docker login -u "\$DH_USER" --password-stdin
                        docker push "\$DH_USER/${IMAGE_NAME}:latest"
                        docker push "\$DH_USER/${IMAGE_NAME}:${env.BUILD_NUMBER}"
                    """
                }
            }
        }
    }

    post {
        always {
            script {
                def statusText = currentBuild.result == 'SUCCESS' || currentBuild.result == null
                    ? "✅ Build completed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
                    : "❌ Build failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}"

                sh """
                    curl -s -X POST "https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/sendMessage" \
                        --data-urlencode "chat_id=${TELEGRAM_CHAT_ID}" \
                        --data-urlencode "text=${statusText}" > /dev/null
                """
            }
        }
        cleanup {
            sh 'docker logout || true'
        }
    }
}
