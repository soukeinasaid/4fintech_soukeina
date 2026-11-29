pipeline {
    agent any

    triggers {
        GenericTrigger(
            causeString: 'GitHub push detected - Pipeline triggered automatically',
            tokenCredentialId: 'github-webhook-token',
            printContributedVariables: false,
            printPostContent: false,
            silentResponse: true
        )
    }

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Cloning GitHub repository...'
                git branch: 'main',
                    url: 'https://github.com/soukeinasaid/4fintech_soukeina.git'
                sh 'ls -la'
            }
        }

        stage('Build and Tests') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'mysql-backend',
                        usernameVariable: 'DB_USERNAME',
                        passwordVariable: 'DB_PASSWORD'
                    )
                ]) {
                    dir('backend') {
                        sh 'mvn clean verify'
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh '''
                            mvn org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar \
                            -Dsonar.projectKey=4fintech_soukeina-backend
                        '''
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker build \
                        -t "$DOCKERHUB_USERNAME/gestion-projets-backend:${BUILD_NUMBER}" \
                        -t "$DOCKERHUB_USERNAME/gestion-projets-backend:latest" \
                        -f backend/Dockerfile backend
                    '''
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USERNAME',
                        passwordVariable: 'DOCKERHUB_PASSWORD'
                    )
                ]) {
                    sh '''
                        printf '%s' "$DOCKERHUB_PASSWORD" | \
                        docker login --username "$DOCKERHUB_USERNAME" --password-stdin

                        trap 'docker logout' EXIT

                        docker push "$DOCKERHUB_USERNAME/gestion-projets-backend:${BUILD_NUMBER}"

                        docker push "$DOCKERHUB_USERNAME/gestion-projets-backend:latest"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: CI/CD Pipeline completed!'
        }

        failure {
            echo 'FAILURE: Check Console Output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
