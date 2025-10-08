pipeline {
    agent any

    environment {
        IMAGE_NAME = "flipcart-demo"
        REGISTRY = "my-docker-registry.example.com" // change if pushing to registry
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                // If you have tests
                sh 'mvn test'
            }
        }
        stage('Docker Build & Push') {
            steps {
                script {
                    dockerImage = docker.build("${IMAGE_NAME}:${env.BUILD_NUMBER}")
                    // Uncomment if you want push
                    // docker.withRegistry("https://${REGISTRY}", 'registry-credentials-id') {
                    //     dockerImage.push()
                    // }
                }
            }
        }
        stage('Deploy') {
            steps {
                // you can define deploy logic, e.g. SSH into server and run docker container
                echo "Deploying..."
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo "Build succeeded"
        }
        failure {
            echo "Build failed"
        }
    }
}
