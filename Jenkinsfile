pipeline {
    agent any

    environment {
        IMAGE_NAME = 'jenkins-docker-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/harshavardhan5423/jenkins-docker-app.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test') {
            steps {
                sh 'npm install'
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d -p 3000:3000 $IMAGE_NAME'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}
