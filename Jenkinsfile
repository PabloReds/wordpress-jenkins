pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
    }

    stages {

        stage('Checkout desde Git') {
            steps {
                deleteDir()
                checkout scm
            }
        }

        stage('Preparar variables') {
            steps {
                sh 'cp .env.example .env'
            }
        }

        stage('Docker Compose Down') {
            steps {
                sh 'docker compose -p wordpress-jenkins down'
            }
        }

        stage('Docker Compose Up') {
            steps {
                sh 'docker compose -p wordpress-jenkins up -d'
            }
        }

        stage('Verificar') {
            steps {
                sh 'docker ps'
            }
        }
    }
}