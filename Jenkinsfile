pipeline {
    agent any
    
    environment {
        DOCKER_IMAGE = "devopsetudiant/spring-backend"
        DOCKER_TAG = "${env.BUILD_ID}"
    }

    stages {
        stage('Checkout du Code') {
            steps {
                checkout scm
            }
        }

        stage('Construction Maven') {
    steps {
        dir('student-management') {
            sh 'mvn clean package -DskipTests'
        }
    }
}
        stage('Création Image Docker') {
    steps {
        dir('student-management') {
            sh 'docker build -t tonusername/student-management:latest .'
        }
    }
stage('DEBUG STRUCTURE') {
    steps {
        sh 'ls -la'
        sh 'ls -la student-management'
    }
}
}
}

        stage('Push vers Docker Hub') {
            steps {
                script {
                    retry(3) { // Pour contrer les erreurs "Connection reset"
                        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                            sh "echo $PASS | docker login -u $USER --password-stdin"
                            sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                            sh "docker push ${DOCKER_IMAGE}:latest"
                        }
                    }
                }
            }
        }
    }
}
