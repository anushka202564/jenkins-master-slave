pipeline {
    agent { label 'jslave-teamA' }

    stages {
        stage('Verify Slave') {
            steps {
                sh '''
                    echo "Running on:"
                    hostname
                    whoami
                    java -version
                    mvn -version
                    git --version
                '''
            }
        }
    }
}
