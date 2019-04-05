pipeline {
    agent { docker { image 'python:latest' } }
    stages {
        stage('build') {
            steps {
                sh 'python --version'
                sh 'whoami; pwd; env'
                sh 'pip install -r requirements.txt'
            }
        }
    }
}
