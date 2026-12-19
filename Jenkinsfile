pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    environment {
        IMAGE = "rouem/spring-k8s-app:ci-${env.BUILD_NUMBER}"
    }

    stages {

        stage('GIT') {
            steps {
                checkout scm
            }
        }

        stage('MAVEN Build') {
            steps {
                sh 'mvn -B clean package'
            }
        }

        stage('DOCKER Build') {
            steps {
                sh 'docker build -t "$IMAGE" .'
            }
        }

        stage('Import Image') {
            steps {
                sh '''#!/bin/bash
set -euo pipefail
docker save "$IMAGE" | docker exec -i devops-tp ctr -n k8s.io images import -
'''
            }
        }

        stage('KUBERNETES Deploy') {
            steps {
                sh '''
                    kubectl set image deployment/spring-app spring-app="$IMAGE" -n devops
                    kubectl rollout status deployment/spring-app -n devops --timeout=600s
                '''
            }
        }

        stage('Test API') {
            steps {
                sh '''
                    kubectl get pods -n devops
                    kubectl get services -n devops
                    curl -i --fail --max-time 90 http://192.168.58.2:30082/timesheet-devops/user/retrieve-all-users
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline CI/CD SUCCESS'
        }
        failure {
            echo 'Pipeline CI/CD FAILED'
        }
    }
}
