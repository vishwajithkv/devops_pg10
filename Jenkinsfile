
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Python Application Check') {
            steps {
                bat '''
                    echo Checking Python version
                    "C:/Users/student/AppData/Local/Python/pythoncore-3.15-64/python.exe" --version

                    echo Checking app.py
                    dir app.py
                '''
            }
        }

        stage('3. Build Docker Image') {
            steps {
                bat 'docker build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo "SUCCESS: Python application Docker image built and pushed!"
        }

        failure {
            echo "FAILED: Check Jenkins Console Output."
        }
    }
}
