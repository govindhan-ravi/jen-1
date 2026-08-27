pipeline {
    agent any
 
    stages {
        stage('Step 1 - Build') {
            steps {
                echo 'Executing Build...'
            }
        }
 
        stage('Step 2 - Test') {
            steps {
                echo 'Executing Tests...'
            }
        }
 
        stage('Step 3 - Code Quality') {
            steps {
                echo 'Running Code Quality Checks...'
            }
        }
 
        stage('Step 4 - Deploy to Staging') {
            steps {
                echo 'Deploying to Staging...'
            }
        }
 
        stage('Step 5 - Deploy to Production') {
            steps {
                echo 'Deploying to Production...'
            }
        }
    }
 
    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}