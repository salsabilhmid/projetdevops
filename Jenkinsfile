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
                dir('student-management') {
                    sh 'ls -la'
                    sh 'mvn clean package -DskipTests'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('student-management') {
                    sh 'mvn sonar:sonar -Dsonar.host.url=http://192.168.50.4:9000'
                }
            }
        }

        stage('SCA - Trivy Dependencies') {
            steps {
                sh '''
                    docker run --rm --volumes-from jenkins -v trivy-cache:/root/.cache/ \
                        aquasec/trivy:0.58.1 rootfs --scanners vuln --exit-code 0 --timeout 20m \
                        --format table \
                        --output $WORKSPACE/trivy-sca-report.txt \
                        $WORKSPACE/student-management/target

                    docker run --rm --volumes-from jenkins -v trivy-cache:/root/.cache/ \
                        aquasec/trivy:0.58.1 rootfs --scanners vuln --exit-code 0 --timeout 20m \
                        --skip-db-update --skip-java-db-update \
                        --format template --template "@/contrib/html.tpl" \
                        --output $WORKSPACE/trivy-sca-report.html \
                        $WORKSPACE/student-management/target

                    cat $WORKSPACE/trivy-sca-report.txt
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'trivy-sca-report.*', allowEmptyArchive: true
                }
            }
        }

        stage('Création Image Docker') {
            steps {
                dir('student-management') {
                    sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} -t ${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push vers Docker Hub') {
            steps {
                echo "Authentification et Push vers Docker Hub..."
                sh "echo \$DOCKERHUB_CREDENTIALS_PSW | docker login -u \$DOCKERHUB_CREDENTIALS_USR --password-stdin"
                retry(3) {
                    timeout(time: 15, unit: 'MINUTES') {
                        sh "docker push ${IMAGE_NAME}:${IMAGE_TAG}"
                    }
                }
                retry(3) {
                    timeout(time: 10, unit: 'MINUTES') {
                        sh "docker push ${IMAGE_NAME}:latest"
                    }
                }
            }
        }

        stage('Déploiement Docker Compose') {
            steps {
                dir('student-management') {
                    sh 'docker compose up -d'
                }
            }
        }

        stage('Monitoring Prometheus & Grafana') {
            steps {
                sh 'docker start prometheus grafana'
                sh 'sleep 10'
                sh 'curl -sf http://192.168.50.4:9090/-/healthy'
                sh 'curl -sf http://192.168.50.4:3000/api/health'
                echo 'Prometheus : http://192.168.50.4:9090/targets'
                echo 'Grafana    : http://192.168.50.4:3000'
            }
        }

        stage('Email Notification') {
            steps {
                emailext(
                    to: 'salsabilhmid22@gmail.com',
                    subject: "SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                    mimeType: 'text/html',
                    body: """
                        <h2 style="color:green;">Pipeline réussi</h2>
                        <p><b>Projet :</b> ${env.JOB_NAME}</p>
                        <p><b>Build :</b> #${env.BUILD_NUMBER}</p>
                        <p><b>Étapes exécutées :</b> Checkout, Maven, SonarQube, SCA Trivy,
                           Image Docker, Push Docker Hub, Docker Compose, Monitoring</p>
                        <p><a href="${env.BUILD_URL}">Voir le build dans Jenkins</a></p>
                    """,
                    attachLog: true
                )
            }
        }
    }

    post {
        failure {
            emailext(
                to: 'salsabilhmid22@gmail.com',
                subject: "FAILURE - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                mimeType: 'text/html',
                body: """
                    <h2 style="color:red;">Échec du pipeline</h2>
                    <p><b>Projet :</b> ${env.JOB_NAME}</p>
                    <p><b>Build :</b> #${env.BUILD_NUMBER}</p>
                    <p><a href="${env.BUILD_URL}console">Voir les logs</a></p>
                """,
                attachLog: true
            )
        }
        always {
            sh 'docker logout || true'
        }
    }
}
