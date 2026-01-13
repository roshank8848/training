pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'make build'
            }
        }
        stage('Test') {
            steps {
                sh 'make test'
            }
        }
        stage('Deploy') {
            steps {
                script {
                    def version = ""
                    try {
                        // Check if current commit is a tag
                        version = sh(script: 'git describe --tags --exact-match', returnStdout: true).trim()
                    } catch (Exception e) {
                        // Not a tag, fall back to dev build
                        version = "dev-${env.BUILD_NUMBER}"
                    }
                    
                    echo "Deploying version: ${version}"
                    sh "mv app app-${version}"
                    archiveArtifacts artifacts: "app-${version}", fingerprint: true
                }
            }
        }
    }
}
