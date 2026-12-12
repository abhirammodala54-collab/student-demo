pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application'
                sh 'mkdir -p build'
                sh 'cp index.html build/'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the application'
                sh 'test -f build/index.html'
                echo 'Test passed!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'
                sh 'mkdir -p /tmp/student-app'
                sh 'cp build/index.html /tmp/student-app/'
                echo 'Deployment completed!'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
