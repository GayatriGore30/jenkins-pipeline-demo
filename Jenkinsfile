pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
                // You can add actual build commands here
                echo 'Build Successful ✅'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying the project...'
                // You can add actual deploy commands here
                echo 'Deployment Successful 🚀'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed ❌'
        }
    }
}
