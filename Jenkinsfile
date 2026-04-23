pipeline {
    agent any

    environment {
        IMAGE_NAME = 'my-node-app'
        CONTAINER_NAME = 'my-node-container'
    }

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning GitHub Repository...'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Stop Old Container') {
            steps {
                echo 'Stopping old container...'
                sh 'docker stop ${CONTAINER_NAME} || true'
                sh 'docker rm ${CONTAINER_NAME} || true'
            }
        }

        stage('Run New Container') {
            steps {
                echo 'Running new container...'
                sh 'docker run -d -p 3000:3000 --name ${CONTAINER_NAME} ${IMAGE_NAME}'
            }
        }
    }

    post {
        success {
            echo 'Deployment Successful! 🚀'
            mail to: 'your-email@gmail.com',
                 subject: '✅ Build SUCCESS - Node App',
                 body: 'Your Node.js app was successfully deployed on AWS EC2!'
        }
        failure {
            echo 'Deployment Failed! ❌'
            mail to: 'your-email@gmail.com',
                 subject: '❌ Build FAILED - Node App',
                 body: 'Something went wrong with your Jenkins pipeline!'
        }
    }
}
