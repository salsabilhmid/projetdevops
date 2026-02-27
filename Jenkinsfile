pipeline {
    agent any

    stages {
        stage('Nettoyage target') {
            steps {
                sh 'mvn clean'
            }
        }
        stage('Compilation et Packaging') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }
        stage('Docker Build & Push') {
            steps {
                script {
                    retry(3) {
                        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                            sh "docker build -t ${USER}/spring-backend:latest ."
                            sh "echo $PASS | docker login -u $USER --password-stdin"
                            sh "docker push ${USER}/spring-backend:latest"
                        }
                    }
                }
            }
        }
    }
}
