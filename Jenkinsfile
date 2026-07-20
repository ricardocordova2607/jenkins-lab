pipeline {

    agent any

    stages {

        stage('Clone') {
            steps {
                echo 'Obtendo código do GitHub'
            }
        }

        stage('Executar Projeto') {
            steps {
                sh 'python3 app.py'
            }
        }

        stage('Finalizado') {
            steps {
                echo 'Pipeline executada com sucesso.'
            }
        }

    }

}
