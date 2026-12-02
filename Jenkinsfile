pipeline {
    agent any
    tools {
        jdk 'JDK-21'
    }
    stage('Checkout') {
        steps {
            checkout scm
        }
    }
    post {
        always {
            junit 'build/test-results/test/*.xml'
        }
    }
}