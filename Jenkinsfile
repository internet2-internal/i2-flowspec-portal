pipeline {
    agent { docker { image 'python:latest' } }
    stages {
        stage('build') {
            steps {
                sh 'python --version'
                sh 'pwd'
                sh 'env'
                sh 'pip install --user -r requirements.txt'
            }
        }
    }
}
