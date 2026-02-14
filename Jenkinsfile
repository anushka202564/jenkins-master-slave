pipeline {
    agent { label 'jslave-teamA' }

    options {
        buildDiscarder(
            logRotator(numToKeepStr: '2', artifactNumToKeepStr: '2')
        )
    }
    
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
