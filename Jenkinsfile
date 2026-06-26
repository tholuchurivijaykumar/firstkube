pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "vijay14082003/demo"
        IMAGE_TAG = "v1"
    }

    stages {

        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {

                    sh """
                    echo \$DOCKER_PASS | docker login -u \$DOCKER_USER --password-stdin
                    docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                    docker logout
                    """
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {

                    def deploymentExists = sh(
                        script: "kubectl get deployment demo >/dev/null 2>&1",
                        returnStatus: true
                    )

                    if (deploymentExists == 0) {

                        sh """
                        kubectl set image deployment/demo demo=${DOCKER_IMAGE}:${IMAGE_TAG}
                        kubectl rollout status deployment/demo
                        """

                    } else {

                        sh """
                        kubectl create deployment demo --image=${DOCKER_IMAGE}:${IMAGE_TAG}
                        kubectl rollout status deployment/demo
                        """

                    }

                }
            }
        }

        stage('Expose Service') {
            steps {
                script {

                    def serviceExists = sh(
                        script: "kubectl get service demo >/dev/null 2>&1",
                        returnStatus: true
                    )

                    if (serviceExists != 0) {

                        sh """
                        kubectl expose deployment demo \
                        --type=NodePort \
                        --port=8080 \
                        --target-port=8080
                        """

                    } else {
                        echo "Service already exists."
                    }

                }
            }
        }

        stage('Verify') {
            steps {
                sh '''
                echo "========== Deployments =========="
                kubectl get deployments

                echo "========== Pods =========="
                kubectl get pods

                echo "========== Services =========="
                kubectl get svc

                echo "========== All Resources =========="
                kubectl get all
                '''
            }
        }
    }

    post {

        success {
            echo "CI/CD Pipeline Executed Successfully!"
        }

        failure {
            echo "Pipeline Failed! Check the console output."
        }

        always {
            cleanWs()
        }
    }
}
