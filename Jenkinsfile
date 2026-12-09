
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'CineStream source code checked out'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -version'
                sh 'mvn clean package'
            }
        }
    }
}
