pipeline {
    agent any

    stages {
        stage('Checkout Verification') {
            steps {
                echo 'Successfully connected to GitHub'
                bat 'dir'
            }
        }

        stage('Build') {
            steps {
                echo 'Application build started'
            }
        }

        stage('Test') {
            steps {
                echo 'Application testing completed'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Application deployment completed'
            }
        }
    }
}
