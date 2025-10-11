pipeline {
    agent any

    environment {
        HUB_USER = "anithavalluri"
        IMAGE_NAME = "${HUB_USER}/flipcart-demo"
        CRED_ID = "dockerhub-cred"
        SONARQUBE_ENV = 'sonarqube' // Name of SonarQube server configured in Jenkins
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
                sh 'mvn test'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONARQUBE_ENV}") {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            mvn sonar:sonar \
                            -Dsonar.projectKey=flipcart \
                            -Dsonar.login=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 2, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build & Push') {
            steps {
                script {
                    def imageTag = "${IMAGE_NAME}:${env.BUILD_NUMBER}"
                    def dockerImage = docker.build(imageTag)
                    docker.withRegistry('', CRED_ID) {
                        dockerImage.push()
                        dockerImage.push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sshagent(credentials: ['ssh-key']) {
                    sh """
                        docker stop flipcart-demo || true
                        docker rm flipcart-demo || true
                        docker pull ${IMAGE_NAME}:${env.BUILD_NUMBER}
                        docker run -d -p 8989:8080 --name flipcart-demo ${IMAGE_NAME}:${env.BUILD_NUMBER}
                    """
                }
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo '✅ Build and deploy succeeded'
        }
        failure {
            echo '❌ Pipeline failed'
        }
    }
}
