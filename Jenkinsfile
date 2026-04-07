pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code...'
                checkout scm
            }
        }
        stage('Build') {
            steps {
                echo 'Build Stage'
                sh 'python3 --version'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
                sh '''
                python3 -c "
import calculator
assert calculator.add(2, 3) == 5
assert calculator.subtract(5, 3) == 2
assert calculator.multiply(2, 3) == 6
assert calculator.divide(6, 3) == 2
print('All tests passed!')
"
                '''
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploy Stage'
                sh 'echo Deploying...'
            }
        }
    }
}
