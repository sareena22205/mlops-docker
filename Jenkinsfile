
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/sareena22205/mlops-docker.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t wine-api:1.0 .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f wine-container || true
                    docker network create mlops-net || true
                    docker run -d \
                    --network mlops-net \
                    --name wine-container wine-api:1.0
                '''
            }
        }

        stage('Test API') {
            steps {
                sh '''
                    sleep 5
                    docker run --rm \
                    --network mlops-net \
                    curlimages/curl:latest \
                    --fail http://wine-container:8000/health
                '''
            }
        }

        stage('Deployment Status') {
            steps {
                echo 'MLOps Docker deployment successful!'
            }
        }
    }

    post {
        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
