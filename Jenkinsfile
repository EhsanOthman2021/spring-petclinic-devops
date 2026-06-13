pipeline {
    agent any

    environment {
        APP_NAME = 'spring-petclinic'
        DOCKER_ID = 'ehsanothman2025'
        IMAGE_TAG = "${BUILD_NUMBER}"
        FULL_IMAGE = "${DOCKER_ID}/${APP_NAME}:${IMAGE_TAG}"
        K8S_DEV_NAMESPACE = 'dev'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Unit Tests') {
            steps {
                sh 'cd app && ./mvnw test "-Dtest=!MySqlIntegrationTests,!PostgresIntegrationTests"'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${FULL_IMAGE} app/"

            }
        }

        stage('Trivy Scan') {
            steps {
                sh '''
                rm -rf .trivy-cache .trivy-tmp
                mkdir -p .trivy-cache .trivy-tmp

                TMPDIR=$WORKSPACE/.trivy-tmp \
                trivy image \
                --scanners vuln \
                --cache-dir $WORKSPACE/.trivy-cache \
                ${FULL_IMAGE} || true
                '''
            }
        }

        stage('Push Docker Image') {
            environment {
                DOCKER_PASS = credentials('DOCKER_HUB_PASS')
            }
            steps {
                sh '''
                echo $DOCKER_PASS | docker login -u $DOCKER_ID --password-stdin
                docker push $FULL_IMAGE
                '''
            }
        }

        stage('Deploy to Dev') {
            steps {
                sh '''
                kubectl set image deployment/petclinic \
                petclinic=$FULL_IMAGE \
                -n $K8S_DEV_NAMESPACE

                kubectl rollout status deployment/petclinic \
                -n $K8S_DEV_NAMESPACE
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh "kubectl get pods -n ${K8S_DEV_NAMESPACE} -o wide"
                sh "kubectl get svc -n ${K8S_DEV_NAMESPACE}"
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully'
        }

        failure {
            echo 'Pipeline failed'
        }
        always {
            sh 'rm -rf .trivy-cache .trivy-tmp || true'
            cleanWs()
        }

    }
}
