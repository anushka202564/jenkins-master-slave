pipeline {
    agent { label 'jslave-teamA' }

     tools {
        maven 'mvn-3.9.12'
    }
    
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
