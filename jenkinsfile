pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/usharanialivelagaddam0108-pixel/sample-app.git'
            }
        }

        stage('Build & Test') {
            steps {
                sh 'python --version'
                sh 'python app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t sample-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run -d sample-app'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished.'
        }
    }
}