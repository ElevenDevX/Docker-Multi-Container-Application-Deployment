
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        MYSQL_DATABASE = 'user_db'
        MYSQL_USER = 'app_user'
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
                    test -f backend/package.json
                    test -f backend/package-lock.json
                    test -f docker-compose.yml
                    echo "Application source files verified"
                '''
            }
        }

        stage('Compose Validation') {
            steps {

                withCredentials([
                    string(credentialsId: 'mysql-root-password',
                           variable: 'MYSQL_ROOT_PASSWORD'),
                    string(credentialsId: 'mysql-app-password',
                           variable: 'MYSQL_PASSWORD')
                ]) {
                    sh 'docker compose config --quiet'
                }
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([
                    string(credentialsId: 'mysql-root-password',
                           variable: 'MYSQL_ROOT_PASSWORD'),
                    string(credentialsId: 'mysql-app-password',
                           variable: 'MYSQL_PASSWORD')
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
                    string(credentialsId: 'mysql-root-password',
                           variable: 'MYSQL_ROOT_PASSWORD'),
                    string(credentialsId: 'mysql-app-password',
                           variable: 'MYSQL_PASSWORD')
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" |
                          docker login -u "$DOCKERHUB_USERNAME" --password-stdin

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
                    string(credentialsId: 'mysql-root-password',
                           variable: 'MYSQL_ROOT_PASSWORD'),
                    string(credentialsId: 'mysql-app-password',
                           variable: 'MYSQL_PASSWORD')
                ]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT

                        echo "$DOCKERHUB_TOKEN" |
                          docker login -u "$DOCKERHUB_USERNAME" --password-stdin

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

                curl --fail --retry 10 --retry-connrefused \
                  --retry-delay 3 http://127.0.0.1:8082/
            '''
        }
    }
}




