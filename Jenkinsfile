node {
    stage('Preparation') {
        checkout scm
    }
    stage('Kubernetes deploy') {
        withKubeConfig([credentialsId: 'minikube-jenkins-robot', serverUrl: 'https://minikube:8443']) {
            sh 'kubectl apply -f elasticsearch-deployment.yaml,elasticsearch-service.yaml'
        }
    }
}
