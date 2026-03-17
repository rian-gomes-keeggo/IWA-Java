pipeline {
    agent any

    stages {
        stage('Hello') {
            steps {
                echo 'Hello World'
                
            }
        }
        stage('Build') {
            steps {
                echo 'Hello World2'

            }
        }
        stage('Fortify SAST') {
            steps {
                sh 'fcli teste'

            }
        }
    }
}
