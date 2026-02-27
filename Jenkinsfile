pipeline {
    agent any
    
    environment {
        JAVA_HOME = "/usr/lib/jvm/java-21-openjdk-amd64"
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
        
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME = 'devopsetudiant/spring-backend' 
        IMAGE_TAG = "${env.BUILD_NUMBER}"
    }
    
    stages {

        stage('Checkout du Code') {
            steps {
                checkout scm
            }
        }
        
        stage('Construction Maven') {
            steps {
                echo "Vérification des versions utilisées par Jenkins :"
                sh 'java -version'
                sh 'mvn clean package -DskipTests'
            }
        }
        
        stage('Création Image Docker') {
            steps {
                echo "Création de l'image Docker..."
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
            }
        }
        
        stage('Push vers Docker Hub') {
            steps {
                echo "Authentification et Push vers Docker Hub..."
                sh "echo \$DOCKERHUB_CREDENTIALS_PSW | docker login -u \$DOCKERHUB_CREDENTIALS_USR --password-stdin"
                sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                sh "docker push ${IMAGE_NAME}:latest"
            }
        }

    }
}
