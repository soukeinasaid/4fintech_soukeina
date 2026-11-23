pipeline {
    agent any

    tools {
        jdk 'JDK_HOME'
        maven 'MAVEN_HOME'
    }

    stages {
        stage('Verification') {
            steps {
                echo 'Repository cloned successfully!'
                sh 'ls -la'
            }
        }

        stage('Build and Tests') {
            steps {
                dir('backend') {
                    sh 'mvn clean verify'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    dir('backend') {
                        sh 'mvn sonar:sonar -Dsonar.projectKey=4fintech_soukeina-backend'
                    }
                }
            }
        }
    }
}
