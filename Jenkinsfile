pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Hibabenamara/DevOps-AppGestionDesProjets.git'
            }
        }
        stage('Build images') {
            steps {
                sh 'docker compose build'
            }
        }
        stage('Deploy') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
        }
        stage('Verify') {
            steps {
                sh 'docker compose ps'
            }
        }
    }
}
