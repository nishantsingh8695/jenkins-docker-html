
pipeline {
    agent any

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Pulling code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image'
                bat 'docker build -t my-web-app:latest .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                echo 'Checking Docker Image'
                bat 'docker images'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo 'Starting Docker Container'
                bat 'docker run -d -p 8081:80 --name my-web-container my-web-app:latest'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
