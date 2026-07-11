pipeline {
    agent any

    stages {

        stage('Detener contenedores') {
            steps {
                bat 'docker compose down'
            }
        }

        stage('Levantar contenedores') {
            steps {
                bat 'docker compose up -d'
            }
        }

        stage('Verificar contenedores') {
            steps {
                bat 'docker ps'
            }
        }

    }
}