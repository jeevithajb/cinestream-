
pipeline {
    agent any
    tools {
    maven 'Maven'
}

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/jeevithajb/cinestream-.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -version'
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t jeevitha015/cinestream:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push jeevitha015/cinestream:latest
                        docker logout
                    '''
                }
            }
        }
        stage('Deploy to Kubernetes') {
    steps {
        sh '''
            kubectl --kubeconfig=/var/jenkins_home/.kube/config set image deployment/cinestream cinestream=jeevitha015/cinestream:latest
            kubectl --kubeconfig=/var/jenkins_home/.kube/config rollout status deployment/cinestream
        '''
    }
}
    }

    post {
        success {
            echo 'CineStream pipeline completed successfully!'
        }
        failure {
            echo 'CineStream pipeline failed!'
        }
    }
}
