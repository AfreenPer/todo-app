
pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'Afreen_creds',
                    url: 'https://github.com/AfreenPer/todo-app.git'
            }
        }

        stage('Validate') {
            steps {
                sh '''
                    node --version
                    npm --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    cd client
                    npm install

                    cd ../server
                    npm install
                '''
            }
        }

        stage('Build') {
            steps {
                dir('client') {
                    sh 'npm run build'
                }
            }
        }

        stage('Test') {
            steps {
                sh '''
                    cd client
                    npm test

                    cd ../server
                    npm test
                '''
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'client/dist/**',
                                 fingerprint: true
            }
        }
    }
}
