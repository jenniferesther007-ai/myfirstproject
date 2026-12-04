pipeline {

    agent any

    stages {

        stage('Start') {
            steps {
                echo 'Welcome to Jenkins!'
            }
        }

        stage('Read File') {
            steps {
                sh 'cat file.txt'
            }
        }

        stage('Finish') {
            steps {
                echo 'Pipeline Completed Successfully!'
            }
        }

    }
}
