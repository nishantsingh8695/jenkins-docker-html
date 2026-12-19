
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my-html-app:v1 .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                bat 'docker images'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker rm -f my-html-container || exit /b 0'
                bat 'docker run -d --name my-html-container -p 8081:80 my-html-app:v1'
            }
        }
    }
}
