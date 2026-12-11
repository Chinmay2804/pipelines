@Library('shared') _
pipeline {
    agent any
    tools {
        maven 'mymaven'
    }
    stages {
        stage('Checkout Code') {
            steps {
                echo 'Checking out code...'
                // Replace with your actual Git checkout command or Jenkins step
                // Example: git url: 'https://github.com/Sonal0409/DevOpsCodeDemo.git', branch: 'main'
                repo('https://github.com/Sonal0409/DevOpsCodeDemo.git')
            }
        }
        stage('Build and Compile code') {
            steps {
                echo 'Building and compiling code...'
                // Replace with your actual build commands
                // Example: mvn clean install -DskipTests
                build('Compile')
                build('Build')
                // Example: Filter logs for warnings, keeping the latest 5
                filterlogs('Warning', 5)
            }
        }
        stage('Unit Tests') {
            steps {
                echo 'Running unit tests...'
                // Replace with your actual test command
                // Example: mvn test
                // If tests produce JUnit XML reports, configure them for Jenkins
                // Example: junit '**/target/surefire-reports/*.xml'
            }
        }
        stage('Static Analysis') {
            steps {
                echo 'Running static analysis...'
                // Replace with your actual static analysis command (e.g., SonarQube scanner)
                // Example: sh './gradlew sonarqube'
            }
        }
        stage('Package Application') {
            steps {
                echo 'Packaging the application...'
                // Replace with your artifact packaging command
                // Example: mvn package -DskipTests
                // Example: sh './gradlew assemble'
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to staging environment...'
                // Replace with your staging deployment script or command
                // Example: script { deploy(environment: 'staging') }
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished. Cleaning up workspace...'
            // Example: cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
            // Example: mail to: 'team@example.com', subject: 'Success - Pipeline ${env.JOB_NAME} #${env.BUILD_NUMBER}', body: 'The pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed!'
            // Example: mail to: 'team@example.com', subject: 'Failure - Pipeline ${env.JOB_NAME} #${env.BUILD_NUMBER}', body: 'The pipeline failed. Check console output for details.'
        }
    }
}
