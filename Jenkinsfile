pipeline {
    agent any

    environment {
        KUBE_NAMESPACE = 'jenkins'
        DEPLOYMENT_NAME = 'nginx-deployment1'
        IMAGE = 'nginx:latest'
        KUBE_API_SERVER = 'https://192.168.3.20:6443' // Replace with actual API server
        KUBE_TOKEN = credentials('jenkins-secret')     // Jenkins credential ID
    }

    stages {
        stage('Create kubeconfig') {
            steps {
                script {
                    writeFile file: 'kubeconfig.yaml', text: """
apiVersion: v1
kind: Config
clusters:
- name: k8s
  cluster:
    server: ${KUBE_API_SERVER}
    insecure-skip-tls-verify: true
users:
- name: jenkins
  user:
    token: ${KUBE_TOKEN}
contexts:
- name: jenkins-context
  context:
    cluster: k8s
    user: jenkins
    namespace: ${KUBE_NAMESPACE}
current-context: jenkins-context
"""
                    // Set KUBECONFIG to use this file
                    env.KUBECONFIG = 'kubeconfig.yaml'
                }
            }
        }

        stage('Create Deployment Manifest') {
            steps {
                script {
                    writeFile file: 'nginx-deployment.yaml', text: """
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ${DEPLOYMENT_NAME}
  namespace: ${KUBE_NAMESPACE}
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx1
  template:
    metadata:
      labels:
        app: nginx1
    spec:
      containers:
      - name: nginx
        image: ${IMAGE}
        ports:
        - containerPort: 80
"""
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh 'kubectl apply -f nginx-deployment.yaml'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh "kubectl rollout status deployment/${DEPLOYMENT_NAME} --namespace=${KUBE_NAMESPACE}"
                sh "kubectl get pods -n ${KUBE_NAMESPACE} -l app=nginx"
            }
        }
    }

    post {
        success {
            echo '✅ NGINX deployment to jenkins namespace successful!'
        }
        failure {
            echo '❌ Deployment failed. Check logs for details.'
        }
    }
}
