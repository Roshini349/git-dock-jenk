
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abc-app"
        PYTHON = "C:/Users/Roshini/AppData/Local/Programs/Python/Python313/python.exe"
        DOCKER = "C:/Users/Roshini/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Application Build & Test') {
            steps {
                bat '"%PYTHON%" app.py'
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded!"
        }
    }
}
