pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'docker build -t devops-demo .'
            }
        }

        stage('Test') {
            steps {
                bat 'docker run --rm devops-demo nginx -t'
            }
        }

        stage('Deploy') {
            steps {
                bat '''
                    docker stop devops-demo-container || exit 0
                    docker rm devops-demo-container || exit 0
                    docker run -d -p 8080:80 --name devops-demo-container devops-demo
                '''
            }
        }
    }
}