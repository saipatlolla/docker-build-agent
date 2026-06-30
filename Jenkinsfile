pipeline {
    agent { label 'rhel9-agent' }

    stages {
        stage('System Check') {
            steps {
                sh '''
                whoami
                hostname
                docker version
                docker ps
                '''
            }
        }
    }
}
