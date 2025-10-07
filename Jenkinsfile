pipeline {
    agent any
    environment {
        JAVA_HOME = 'C:/Program Files/Java/jdk-17'
    }
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Build & Test') {
            steps {
                script {
                    bat 'mvn -B clean test'
                }
            }
        }
    }
}
