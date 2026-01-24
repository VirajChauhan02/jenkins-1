pipeline {
    agent any

    environment {
        JAVA_HOME = 'C:\\Program Files\\Java\\jdk-21.0.10'
        PATH = "${JAVA_HOME}\\bin;${env.PATH}"
    }

    tools {
        maven 'M3'
    }

    stages {

        stage('Maven version') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('GetCode') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/VirajChauhan02/jenkins-1.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('SonarQube analysis') {
            steps {
                withSonarQubeEnv('sonar_v') {
                    bat 'mvn sonar:sonar'
                }
            }
        }
    }
}
