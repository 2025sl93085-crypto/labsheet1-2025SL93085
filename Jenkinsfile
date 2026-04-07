pipeline {
    agent any
    stages { 
        stage('Checkout') {
            steps {
                git branch:'main',url:'https://github.com/2025sl93085-crypto/labsheet1-2025SL93085.git'
            }
        }
        stage('Build') {
            steps {
                sh 'echo "Build Stage"'
            }
        }
        stage('Test') {
            steps {
                sh '''
                python3 calculator.py
                '''
            }
        }
        stage ('Deploy') {
            steps {
                h 'echo "Deploy Stage"'
            }
        }
    }
}
