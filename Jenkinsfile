
pipeline {
    agent any

    stages {

        stage('Welcome') {
            steps {
                echo 'Welcome to Zomato Application Deployment!'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Checking out Zomato source code'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Zomato Application'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Zomato Application'
                sh 'test -f index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Zomato Application'
                sh '''
                    sudo mkdir -p /var/www/html
                    sudo cp index.html /var/www/html/index.html
                '''
            }
        }
    }

    post {
        success {
            echo 'Zomato Application deployed successfully!'
        }

        failure {
            echo 'Zomato Deployment Failed!'
        }
    }
}
