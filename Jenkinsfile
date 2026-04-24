pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t gym-website .'
            }
        }

        stage('Remove Old Container') {
            steps {
                sh 'docker rm -f gym-container || true'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 80:80 --name gym-container gym-website'
            }
        }

        stage('Verify') {
            steps {
                sh 'docker ps'
            }
        }
    }
}