
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code checked out successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x app.sh'
                sh './app.sh'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing completed successfully'
            }
        }
    }

    post {
        success {
            echo 'Git integration test successful!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
