pipeline {
    agent { docker { image 'python:latest' } }
    stages {
        stage('build') {
            steps {
                sh 'python --version'
                sh 'pwd'
                sh 'env'
                sh 'cat /proc/1/cgroup'
//                sh 'pip install --user -r requirements.txt'
            }
        }
    }
}
