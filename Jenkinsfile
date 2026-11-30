pipeline {
    agent {
        label 'rootless-docker'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Habit Tracker source code'
                checkout scm
            }
        }

        stage('Backend Validation') {
            steps {
                sh '''
                    echo "Validating backend JavaScript..."

                    docker run --rm \
                        -v "$WORKSPACE/backend:/app:ro" \
                        -w /app \
                        node:20-alpine \
                        sh -c 'find . -type f -name "*.js" -not -path "*/node_modules/*" -exec node --check {} \\;'
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh '''
                    echo "Building Habit Tracker Docker images..."

                    docker compose build frontend backend
                '''
            }
        }
    }

    post {
        success {
            echo 'Habit Tracker CI pipeline completed successfully!'
        }

        failure {
            echo 'Habit Tracker CI pipeline failed. Check the logs.'
        }

        always {
            echo 'CI pipeline execution finished.'
        }
    }
}
