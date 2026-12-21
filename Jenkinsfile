
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        MYSQL_DATABASE = 'user_db'
        MYSQL_USER = 'app_user'
        COMPOSE_PROJECT_NAME = 'three-tier-cicd'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                sh 'git rev-parse --short HEAD'
            }
        }

        stage('Source Validation') {
            steps {
                sh '''
                    test -f frontend/package.json
                    test -f frontend/Dockerfile
                    test -f frontend/nginx.conf
                    test -f backend/package.json
                    test -f backend/package-lock.json
                    test -f backend/Dockerfile
                    test -f database/Dockerfile
                    test -f docker-compose.yml
                    echo "Application source files verified"
                '''
            }
        }

        stage('Compose Validation') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-app-password',
                        variable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh 'docker compose config --quiet'
                }
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-app-password',
                        variable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh 'docker compose --parallel 1 build'
                }
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds-1',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    ),
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-app-password',
                        variable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" |
                            docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker compose push
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds-1',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    ),
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-app-password',
                        variable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" |
                            docker login \
                            -u "$DOCKERHUB_USERNAME" \
                            --password-stdin

                        docker compose pull

                        docker compose up -d --no-build
                    '''
                }
            }
        }

        stage('Health Verification') {
            steps {
                withCredentials([
                    string(
                        credentialsId: 'mysql-root-password',
                        variable: 'MYSQL_ROOT_PASSWORD'
                    ),
                    string(
                        credentialsId: 'mysql-app-password',
                        variable: 'MYSQL_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker compose ps

                        curl --fail \
                            --retry 10 \
                            --retry-connrefused \
                            --retry-delay 3 \
                            http://127.0.0.1:8082/
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout >/dev/null 2>&1 || true'
        }

        success {
            echo 'Three-tier application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins Console Output.'
        }
    }
}



