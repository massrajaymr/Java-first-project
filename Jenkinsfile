pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'maven310'
    }

    stages {

        stage('Build') {
            steps {
                echo 'Compiling Java Application'
                bat 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Unit Tests'
                bat 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating JAR File'
                bat 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Executing Java Application'
                bat 'java -jar target\\java-first-project-1.0-SNAPSHOT.jar'
            }
        }
    }
}
