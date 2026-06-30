pipeline {
    agent { label 'rhel9-agent' }

    stages {

        stage('Clean Workspace') {
            steps {
                sh 'rm -rf *'
            }
        }

        stage('Run Maven in Docker') {
            steps {
                sh '''
                docker run --rm \
                -v $WORKSPACE:/workspace \
                -w /workspace \
                maven:3.9-eclipse-temurin-17 \
                mvn -v
                '''
            }
        }
    }
}
