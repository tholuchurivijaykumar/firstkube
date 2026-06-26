pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "vijay14082003/demo"
        IMAGE_TAG = "vijay"
        // Ensure KUBECONFIG is set if Jenkins is not on the same node as the cluster
        // KUBECONFIG = "/var/lib/jenkins/.kube/config" 
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                // Use sh inside a tool block or ensure maven is in PATH
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    script {
                        sh "echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin"
                        sh "docker push ${DOCKER_IMAGE}:${IMAGE_TAG}"
                        sh "docker logout"
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Check if deployment exists to decide between set image or create
                    def deploymentExists = sh(script: "kubectl get deployment demo", returnStatus: true) == 0
                    
                    if (deploymentExists) {
                        sh "kubectl set image deployment/demo demo=${DOCKER_IMAGE}:${IMAGE_TAG}"
                    } else {
                        sh "kubectl create deployment demo --image=${DOCKER_IMAGE}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Expose Service') {
            steps {
                script {
                    def serviceExists = sh(script: "kubectl get service demo", returnStatus: true) == 0
                    if (!serviceExists) {
                        sh "kubectl expose deployment demo --type=NodePort --port=8080 --target-port=8080"
                    }
                }
            }
        }

        stage('Verify') {
            steps {
                sh 'kubectl get all'
            }
        }
    }

    post {
        success { echo 'CI/CD Pipeline Executed Successfully!' }
        failure { echo 'Pipeline Failed! Check console for errors.' }
    }
}
