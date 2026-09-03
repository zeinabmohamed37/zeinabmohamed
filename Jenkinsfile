pipeline {
    agent any

    environment {
        DOCKERHUB_REPOSITORY = 'zeinabelgharbawy/myapp'

        // Jenkins Build Number = image tag
        IMAGE_TAG = "${BUILD_NUMBER}"

        IMAGE_NAME = "${DOCKERHUB_REPOSITORY}:${IMAGE_TAG}"
    }

    stages {

        stage('Checkout') {
            steps {
                deleteDir()

                git branch: 'main',
                    credentialsId: 'github_credential',
                    url: 'https://github.com/zeinabmohamed37/zeinabmohamed.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME} .
                '''
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                        -u "$DOCKER_USERNAME" \
                        --password-stdin
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh '''
                    docker push ${IMAGE_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${IMAGE_NAME} pushed to Docker Hub"
        }

        failure {
            echo "Pipeline failed!"
        }
    }
}
