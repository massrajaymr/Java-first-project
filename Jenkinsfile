pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'maven310'
    }

    environment {
        APP_NAME = 'java-first-project'
        ENVIRONMENT_NAME = 'DEV'
        VERSION = '1.0-SNAPSHOT'
    }

    stages {

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo "Testing ${APP_NAME}"
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo "Packaging ${APP_NAME}"
                bat 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                echo "Deploying ${APP_NAME}"
                echo "Environment: ${ENVIRONMENT_NAME}"
                echo "Version: ${VERSION}"

                bat 'java -jar target\\java-first-project-1.0-SNAPSHOT.jar'
            }
        }

	 post {
        always {
            echo 'Pipeline execution completed'
             }
   	 }
    }
}
