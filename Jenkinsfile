pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/Faiza-riaz20/todo-app.git'
            }
        }
        stage('Build') {
            steps {
                sh 'docker build -t todo-app .'
            }
        }
        stage('Test') {
            steps {
                sh 'docker build -f Dockerfile.test -t todo-test .'
                sh 'docker run --rm todo-test'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker-compose down || true'
                sh 'docker-compose up -d app'
            }
        }
    }
}
