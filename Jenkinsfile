pipeline {
    agent any
    tools {
        jdk 'JDK-21'
    }
    stages {
        stage('Checkout') {
            checkout scm
        }
        stage('Build and Test') {
            steps {
                bat 'gradlew.bat clean test'
            }
        }
    }
    post {
        always {
            junit 'build/test-results/test/*.xml'
        }
    }
}