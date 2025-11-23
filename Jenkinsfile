pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "yourdockeruser/springboot-maven-demo:latest"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                sh "mvn -q -DskipTests package"
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE} ."
            }
        }

        stage('Docker Push') {
            when {
                expression { return env.DOCKER_USER && env.DOCKER_PASS }
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh """
                        echo "$PASS" | docker login -u "$USER" --password-stdin
                        docker push ${DOCKER_IMAGE}
                        docker logout
                    """
                }
            }
        }

        stage('Run Container (optional)') {
            steps {
                sh """
                    docker rm -f springboot-demo || true
                    docker run -d --name springboot-demo -p 8080:8080 ${DOCKER_IMAGE}
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline finished successfully!"
        }
    }
}

