pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        ECR_REGISTRY = '613538399934.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'myapp'

        // Jenkins Build Number = image tag
        IMAGE_TAG = "${BUILD_NUMBER}"

        IMAGE_NAME = "${ECR_REGISTRY}/${ECR_REPOSITORY}:${IMAGE_TAG}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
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
stage('Login to ECR') {
    steps {
        withCredentials([
            [$class: 'AmazonWebServicesCredentialsBinding',
             credentialsId: 'aws-jenkinsuser']
        ]) {
            sh '''
                aws ecr get-login-password \
                --region us-east-1 | \
                docker login \
                --username AWS \
                --password-stdin 613538399934.dkr.ecr.us-east-1.amazonaws.com
            '''
        }
    }
}

        stage('Push to ECR') {
            steps {
                sh '''
                    docker push ${IMAGE_NAME}
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${IMAGE_NAME} pushed to ECR"
        }

        failure {
            echo "Pipeline failed!"
        }
    }
}
