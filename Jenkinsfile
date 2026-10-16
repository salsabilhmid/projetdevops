pipeline {
    agent any
    environment {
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
                dir('student-management') {
                    sh 'ls -la'
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                dir('student-management') {
                    sh './mvnw org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3916:sonar -Dsonar.host.url=http://192.168.50.4:9000 -Dsonar.login=admin -Dsonar.password=sonar'
                }
            }
        }
        stage('Création Image Docker') {
            steps {
                dir('student-management') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
                    sh "docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:latest"
                }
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
