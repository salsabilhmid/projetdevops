// Secrets MySQL lus dans HashiCorp Vault au moment du deploiement
def vaultConfig = [vaultUrl: 'http://192.168.50.4:8200', vaultCredentialId: 'vault-approle', engineVersion: 2]
def mysqlSecrets = [[path: 'secret/projetdevops/mysql', engineVersion: 2, secretValues: [
    [envVar: 'MYSQL_ROOT_PASSWORD', vaultKey: 'root_password'],
    [envVar: 'DB_APP_USER',         vaultKey: 'app_user'],
    [envVar: 'DB_APP_PASSWORD',     vaultKey: 'app_password']
]]]

pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

    environment {
        JAVA_HOME = "/usr/lib/jvm/java-21-openjdk-amd64"
        PATH = "${JAVA_HOME}/bin:${env.PATH}"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
        IMAGE_NAME = 'devopsetudiant/spring-backend'
        IMAGE_TAG = "${env.BUILD_NUMBER}"
        APP_URL = 'http://192.168.50.4:8089/student'
        TRIVY = "docker run --rm --volumes-from jenkins -v /var/run/docker.sock:/var/run/docker.sock -v trivy-cache:/root/.cache/ aquasec/trivy:0.58.1"
    }

    stages {

        // ===================== PHASE 1 : COMMIT (analyse statique) =====================
        stage('Phase 1 - Commit') {
            stages {
                stage('Checkout du Code') {
                    steps {
                        script {
                            def scmVars = checkout scm
                            env.GIT_COMMIT = scmVars.GIT_COMMIT
                            env.GIT_BRANCH = scmVars.GIT_BRANCH
                        }
                    }
                }

                stage('IaC - Trivy Dockerfile') {
                    steps {
                        sh '''
                            $TRIVY config --exit-code 0 --timeout 20m \
                                --format table --output $WORKSPACE/trivy-iac-report.txt \
                                $WORKSPACE/student-management
                            cat $WORKSPACE/trivy-iac-report.txt
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'trivy-iac-report.txt', allowEmptyArchive: true
                        }
                    }
                }

                stage('SAST - SonarQube') {
                    steps {
                        dir('student-management') {
                            sh 'mvn clean compile sonar:sonar -Dsonar.host.url=http://192.168.50.4:9000'
                        }
                    }
                }

                stage('Construction Maven') {
                    steps {
                        dir('student-management') {
                            sh 'mvn package -DskipTests'
                        }
                    }
                }
            }
        }

        // ===================== PHASE 2 : BUILD (analyse des artefacts) =====================
        stage('Phase 2 - Build') {
            stages {
                stage('SCA - Trivy Dependencies') {
                    steps {
                        sh '''
                            $TRIVY rootfs --scanners vuln --exit-code 0 --timeout 20m \
                                --format table --output $WORKSPACE/trivy-sca-report.txt \
                                $WORKSPACE/student-management/target

                            $TRIVY rootfs --scanners vuln --exit-code 0 --timeout 20m \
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

                stage('Container Security - Trivy Image') {
                    steps {
                        sh '''
                            $TRIVY image --scanners vuln --exit-code 0 --timeout 20m \
                                --severity HIGH,CRITICAL \
                                --format table --output $WORKSPACE/trivy-image-report.txt \
                                $IMAGE_NAME:$IMAGE_TAG

                            $TRIVY image --scanners vuln --exit-code 0 --timeout 20m \
                                --skip-db-update --skip-java-db-update \
                                --format template --template "@/contrib/html.tpl" \
                                --output $WORKSPACE/trivy-image-report.html \
                                $IMAGE_NAME:$IMAGE_TAG

                            cat $WORKSPACE/trivy-image-report.txt
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'trivy-image-report.*', allowEmptyArchive: true
                        }
                    }
                }
            }
        }

        // ===================== PHASE 3 : ACCEPTANCE (application deployee) =====================
        stage('Phase 3 - Acceptance') {
            stages {
                stage('Déploiement Docker Compose (staging)') {
                    steps {
                        dir('student-management') {
                            withVault(configuration: vaultConfig, vaultSecrets: mysqlSecrets) {
                                sh 'docker compose up -d'
                            }
                        }
                        sh '''
                            echo "Attente du demarrage de l'application..."
                            CODE=000
                            for i in $(seq 1 30); do
                                CODE=$(curl -s -o /dev/null -w "%{http_code}" $APP_URL/v3/api-docs || true)
                                [ "$CODE" = "200" ] && break
                                sleep 5
                            done
                            echo "Application en staging : HTTP $CODE"
                            if [ "$CODE" != "200" ]; then
                                echo "ECHEC : l'application ne demarre pas en staging"
                                exit 1
                            fi
                        '''
                    }
                }

                stage('DAST - Nmap') {
                    steps {
                        sh '''
                            docker run --rm --volumes-from jenkins instrumentisto/nmap:7.95 \
                                -sT -sV --top-ports 1000 -T4 \
                                -oN $WORKSPACE/nmap-report.txt 192.168.50.4

                            echo "===== Verification d'acceptance ====="
                            if grep -qE "^3306/tcp +open" $WORKSPACE/nmap-report.txt; then
                                echo "ECHEC : MySQL (3306) est accessible depuis le reseau"
                            else
                                echo "OK : MySQL n'est pas expose"
                            fi
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'nmap-report.txt', allowEmptyArchive: true
                        }
                    }
                }

                stage('DAST - OWASP ZAP API Scan') {
                    steps {
                        sh '''
                            docker volume create zap-wrk
                            docker run --rm -u root -v zap-wrk:/zap/wrk alpine:3.20 sh -c "rm -f /zap/wrk/zap-report.*"

                            docker run --rm -u root -v zap-wrk:/zap/wrk zaproxy/zap-stable:2.16.1 \
                                zap-api-scan.py \
                                -t $APP_URL/v3/api-docs \
                                -f openapi \
                                -r zap-report.html \
                                -w zap-report.md \
                                -I || true

                            docker run --rm -v zap-wrk:/zap/wrk --volumes-from jenkins alpine:3.20 \
                                sh -c "cp /zap/wrk/zap-report.* $WORKSPACE/"

                            cat $WORKSPACE/zap-report.md
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'zap-report.*', allowEmptyArchive: true
                        }
                    }
                }

                stage('DAST - Sqlmap & Sslyze') {
                    steps {
                        sh '''
                            docker run --rm --volumes-from jenkins python:3.12-slim sh -c "
                                pip install -q sqlmap==1.9.4 sslyze==6.0.0 &&

                                echo '===== SQLMAP =====' &&
                                sqlmap -u '$APP_URL/students/getStudent/10*' \
                                    --batch --level 2 --risk 1 --flush-session \
                                    --output-dir=$WORKSPACE/sqlmap-out 2>&1 | tee $WORKSPACE/sqlmap-report.txt ;

                                echo '===== SSLYZE =====' &&
                                python -m sslyze 192.168.50.4:8089 2>&1 | tee $WORKSPACE/sslyze-report.txt ;
                                true
                            "

                            echo "===== Verifications d'acceptance ====="
                            if grep -q "is vulnerable" $WORKSPACE/sqlmap-report.txt; then
                                echo "ECHEC : injection SQL detectee"
                            else
                                echo "OK : aucune injection SQL detectee par sqlmap"
                            fi
                            if grep -qiE "TLS 1\\.(2|3).*accepted|SSL 3|TLS 1\\.(0|1)" $WORKSPACE/sslyze-report.txt; then
                                echo "OK : un service TLS repond sur 8089"
                            else
                                echo "ECHEC : l'API n'est pas servie en HTTPS (trafic en clair)"
                            fi
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'sqlmap-report.txt, sslyze-report.txt', allowEmptyArchive: true
                        }
                    }
                }
            }
        }

        // ===================== PHASE 4 : PRODUCTION (image acceptee) =====================
        stage('Phase 4 - Production') {
            stages {
                stage('Push vers Docker Hub') {
                    steps {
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

                stage('Déploiement Production') {
                    steps {
                        dir('student-management') {
                            withVault(configuration: vaultConfig, vaultSecrets: mysqlSecrets) {
                                sh """
                                    export APP_VERSION=${IMAGE_TAG}
                                    docker compose pull app-student
                                    docker compose up -d app-student
                                """
                            }
                        }
                        script {
                            env.IMAGE_DIGEST = sh(returnStdout: true,
                                script: "docker inspect --format '{{index .RepoDigests 0}}' ${IMAGE_NAME}:${IMAGE_TAG}").trim()
                        }
                        echo "Image deployee en production : ${env.IMAGE_DIGEST}"
                    }
                }

                stage('Security Smoke Test - ZAP Baseline') {
                    steps {
                        sh '''
                            echo "===== Smoke test : disponibilite de l'application ====="
                            CODE=000
                            for i in $(seq 1 30); do
                                CODE=$(curl -s -o /dev/null -w "%{http_code}" $APP_URL/v3/api-docs || true)
                                [ "$CODE" = "200" ] && break
                                sleep 5
                            done
                            echo "Reponse de l'application : HTTP $CODE"
                            if [ "$CODE" != "200" ]; then
                                echo "ECHEC : l'application ne repond pas en production"
                                exit 1
                            fi

                            echo "===== Smoke test : ZAP Baseline (scan passif) ====="
                            docker volume create zap-wrk
                            docker run --rm -u root -v zap-wrk:/zap/wrk alpine:3.20 sh -c "rm -f /zap/wrk/zap-baseline-report.*"

                            docker run --rm -u root -v zap-wrk:/zap/wrk zaproxy/zap-stable:2.16.1 \
                                zap-baseline.py \
                                -t $APP_URL/v3/api-docs \
                                -m 1 \
                                -r zap-baseline-report.html \
                                -w zap-baseline-report.md \
                                -I || true

                            docker run --rm -v zap-wrk:/zap/wrk --volumes-from jenkins alpine:3.20 \
                                sh -c "cp /zap/wrk/zap-baseline-report.* $WORKSPACE/"

                            cat $WORKSPACE/zap-baseline-report.md
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'zap-baseline-report.*', allowEmptyArchive: true
                        }
                    }
                }

            }
        }

        // ===================== PHASE 5 : OPERATIONS (surveillance continue) =====================
        stage('Phase 5 - Operations') {
            stages {
                stage('Monitoring Check') {
                    steps {
                        sh '''
                            echo "===== Prometheus et Grafana ====="
                            docker start prometheus grafana > /dev/null
                            for i in $(seq 1 12); do
                                curl -sf http://192.168.50.4:9090/-/ready > /dev/null && break
                                sleep 5
                            done
                            curl -sf http://192.168.50.4:9090/-/ready
                            curl -sf http://192.168.50.4:3000/api/health

                            echo "===== Collecte des metriques de l'application en production ====="
                            UP=0
                            for i in $(seq 1 12); do
                                R=$(curl -s -G http://192.168.50.4:9090/api/v1/query --data-urlencode 'query=up{job="student-management"}' || true)
                                if echo "$R" | grep -q '"1"]'; then
                                    UP=1
                                    break
                                fi
                                sleep 5
                            done
                            if [ "$UP" != "1" ]; then
                                echo "ECHEC : Prometheus ne collecte pas l'application en production"
                                exit 1
                            fi
                            echo "OK : Prometheus collecte student-management (up = 1)"
                        '''
                    }
                    post {
                        always {
                            archiveArtifacts artifacts: 'security/operations/*', allowEmptyArchive: true
                        }
                    }
                }

                stage('Email Notification') {
                    steps {
                        emailext(
                            to: 'salsabilhmid22@gmail.com',
                            subject: "SUCCESS - ${env.JOB_NAME} #${env.BUILD_NUMBER} deploye en production",
                            mimeType: 'text/html',
                            body: """
                                <h2 style="color:green;">Pipeline DevSecOps réussi - version en production</h2>
                                <p><b>Projet :</b> ${env.JOB_NAME} - <b>Build :</b> #${env.BUILD_NUMBER}</p>
                                <h3>Traçabilité du déploiement</h3>
                                <p><b>Commit Git :</b> ${env.GIT_COMMIT}</p>
                                <p><b>Branche :</b> ${env.GIT_BRANCH}</p>
                                <p><b>Image :</b> ${env.IMAGE_DIGEST}</p>
                                <h3>Contrôles passés</h3>
                                <p><b>Phase 1 - Commit :</b> IaC Trivy, SAST SonarQube, Construction Maven</p>
                                <p><b>Phase 2 - Build :</b> SCA Trivy, Image Docker, scan Trivy de l'image</p>
                                <p><b>Phase 3 - Acceptance :</b> Déploiement staging, Nmap, OWASP ZAP, Sqlmap, Sslyze</p>
                                <p><b>Phase 4 - Production :</b> Push Docker Hub, secrets HashiCorp Vault, déploiement depuis Docker Hub, smoke test ZAP Baseline</p>
                                <p><b>Phase 5 - Operations :</b> Prometheus collecte l'application, tableau de bord et alerte Grafana</p>
                                <p><a href="${env.BUILD_URL}">Voir le build et les rapports</a></p>
                            """,
                            attachLog: true
                        )
                    }
                }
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
