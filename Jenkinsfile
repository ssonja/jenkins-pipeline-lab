pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out by Jenkins'
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing the application...'
                sh 'mkdir -p build-output'
                sh 'sh app.sh > build-output/app.log'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application output...'
                sh 'grep -q "Application completed successfully!" build-output/app.log'
                echo 'Test passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Simulating deployment...'
                sh 'cat build-output/app.log'
                echo 'Deployment simulation complete!'
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'build-output/*',
                             allowEmptyArchive: true
            echo 'Pipeline finished.'
        }
        success {
            echo 'All stages passed!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}