pipeline {
    agent any
    tools {
        jdk 'JDK21'
        maven 'maven310'
    }
    stages {
        stage('Build') {
            steps {
                echo 'Starting Maven Build'
                bat 'mvn clean package'
            }
        }
        stage('Execute') {
            steps {
                echo 'Executing Java Application'
                bat 'java -jar target\\java-first-project-1.0-SNAPSHOT.jar'
            }
        }
    }
}
