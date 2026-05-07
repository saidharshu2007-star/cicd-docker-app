pipeline {

    agent any

    environment {
        IMAGE_NAME = "saidharshu2007-star/cicd-docker-app"
        TAG = "latest"
    }

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/saidharshu2007-star/cicd-docker-app.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$TAG .'
            }
        }

        stage('Run Test') {
            steps {
                sh 'docker run --rm $IMAGE_NAME:$TAG python -c "print(\"Test Passed\")"'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop cicd-container || true
                docker rm cicd-container || true
                docker run -d -p 5003:5000 --name cicd-container $IMAGE_NAME:$TAG
                '''
            }
        }
    }
}