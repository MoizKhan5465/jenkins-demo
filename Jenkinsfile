pipeline {

    agent any

    stages {

        stage('Checkout') {

            steps {
                checkout scm
            }

        }

        stage('Environment Check') {

            steps {

                sh 'python3 --version'

                sh 'pwd'

            }

        }

        stage('Run Tests') {

            steps {

                sh 'python3 -m unittest -v'

            }

        }

        stage('Create Artifact') {

            steps {

                sh '''
                    mkdir -p dist
                    cp app.py dist/
                    cp index.html dist/
                    cp Dockerfile dist/
                    tar -czf application.tar.gz dist/
                '''

            }

        }

        stage('Archive') {

            steps {

                archiveArtifacts(
                    artifacts: 'application.tar.gz'
                )

            }

        }

    }

    post {

        success {
            echo 'All stages completed successfully'
        }

        failure {
            echo 'Pipeline execution failed'
        }

        always {
            echo 'Pipeline execution finished'
        }

    }

}