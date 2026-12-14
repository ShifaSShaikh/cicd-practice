pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        AWS_REGION   = 'us-east-1'
        ECR_REGISTRY = '131904956949.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPO     = 'cicd-demo'
        IMAGE_NAME   = 'cicd-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE:/app" \
                      -w /app \
                      -e PYTHONPATH=/app \
                      python:3.12-slim \
                      sh -c "pip install --no-cache-dir -r requirements-dev.txt && pytest -q"
                '''
            }
        }
        stage('Validate Helm Chart') {
            steps {
                sh '''
                    set -e

                    helm lint helm/payment-service

                    helm template payment-service \
                      helm/payment-service \
                      --namespace payments \
                      > rendered-manifests.yaml

                    kubeconform -strict rendered-manifests.yaml
                '''
            }
        }
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                    docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${ECR_REGISTRY}/${ECR_REPO}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region "$AWS_REGION" \
                      | docker login --username AWS --password-stdin "$ECR_REGISTRY"

                    docker push "${ECR_REGISTRY}/${ECR_REPO}:${BUILD_NUMBER}"
                '''
            }
        }
        
        stage('Deploy to Kind Kubernetes') {
            steps {
                sh '''
                    set -e
                    set +x

                    export KUBECONFIG=$HOME/.kube/kind-config

                    IMAGE_URI="${ECR_REGISTRY}/${ECR_REPO}:${BUILD_NUMBER}"

                    echo "Deploying image: ${IMAGE_URI}"

                    # Verify Kubernetes API connectivity
                    kubectl cluster-info
                    
                    # Ensure namespace exists
                     kubectl create namespace payments \
                         --dry-run=client -o yaml | kubectl apply -f -
                    # Obtain fresh ECR credentials
                    ECR_PASSWORD=$(aws ecr get-login-password \
                        --region "$AWS_REGION")

                    # Create or refresh Kubernetes image pull secret
                    kubectl create secret docker-registry ecr-registry-secret \
                        --namespace payments \
                        --docker-server="$ECR_REGISTRY" \
                        --docker-username=AWS \
                        --docker-password="$ECR_PASSWORD" \
                        --dry-run=client -o yaml | kubectl apply -f -
           
                    unset ECR_PASSWORD
                    # Deploy application using Helm
                    helm upgrade --install payment-service \
                       helm/payment-service \
                       --namespace payments \
                       --create-namespace \
                       --set image.repository="${ECR_REGISTRY}/${ECR_REPO}" \
                       --set image.tag="${BUILD_NUMBER}"

                    # Wait for successful rollout
                    kubectl rollout status deployment/payment-service \
                        --namespace payments \
                        --timeout=180s
                    # Verify application health
                    kubectl run payment-service-smoke \
                        --namespace payments \
                        --image=curlimages/curl:latest \
                        --restart=Never \
                        --rm -i \
                        --command -- \
                        curl --fail --silent --show-error \
                        http://payment-service/health
                    echo "Kubernetes deployment successful"
                '''
            }
        }

    }
    post {
        always {
            echo 'CI/CD pipeline finished. Review the stage results above.'
        }
    }
}
