
pipeline {
    agent any

    environment {
        KUBECONFIG = 'C:\\Users\\ADMIN\\.kube\\config'
    }

    stages {
        stage('Check Kubernetes') {
            steps {
                bat 'kubectl get nodes'
            }
        }

        stage('Scale to Three Replicas') {
            steps {
                bat 'kubectl scale deployment/emergency-ai-frontend --replicas=3'
            }
        }

        stage('Verify Replicas') {
            steps {
                bat 'kubectl rollout status deployment/emergency-ai-frontend --timeout=120s'
                bat 'kubectl get deployment emergency-ai-frontend'
                bat 'kubectl get pods'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Deployment scaled to three replicas.'
        }
        failure {
            echo 'FAILED: Check Console Output.'
        }
    }
}
