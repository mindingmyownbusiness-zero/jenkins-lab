pipeline {
    agent any

    stages {
        stage('Check Python') {
            steps {
                sh 'python3 --version'
            }
        }

        stage('Checkout') {
            steps {
                echo 'Repositorio descargado correctamente'
            }
        }

        stage('Build') {
            steps {
                echo 'Iniciando compilación...'
                sh 'echo "Ejecutando comandos Linux desde Jenkins"'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Test') {
            steps {
                echo 'Pipeline ejecutado automáticamente desde GitHub'
            }
        }
    }
}
