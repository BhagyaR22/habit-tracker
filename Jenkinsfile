pipeline {
    agent {
        label 'rootless-docker'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_USERNAME = 'bhagyaranaweera'
        BACKEND_IMAGE = 'bhagyaranaweera/habit-tracker-backend'
        FRONTEND_IMAGE = 'bhagyaranaweera/habit-tracker-frontend'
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
                        node -e '
                            const fs = require("fs");
                            const path = require("path");
                            const { execFileSync } = require("child_process");

                            function check(dir) {
                                for (const entry of fs.readdirSync(dir, { withFileTypes: true })) {
                                    const full = path.join(dir, entry.name);

                                    if (entry.isDirectory()) {
                                        if (entry.name !== "node_modules") check(full);
                                    } else if (entry.isFile() && entry.name.endsWith(".js")) {
                                        console.log("Checking: " + full);
                                        execFileSync("node", ["--check", full], { stdio: "inherit" });
                                    }
                                }
                            }

                            check(".");
                        '
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                sh '''
                    echo "Building Habit Tracker images..."

                    docker compose -p habit-tracker-ci build frontend backend

                    docker image inspect habit-tracker-ci-backend:latest
                    docker image inspect habit-tracker-ci-frontend:latest
                '''
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        set -eu
                        set +x

                        DOCKER_CONFIG=$(mktemp -d)
                        export DOCKER_CONFIG
                        export DOCKER_HOST=unix:///run/user/1001/docker.sock

                        trap 'docker logout >/dev/null 2>&1 || true; rm -rf "$DOCKER_CONFIG"' EXIT

                        echo "Logging in to Docker Hub..."

                        printf '%s' "$DOCKERHUB_TOKEN" | \
                            docker login \
                            --username "$DOCKERHUB_USER" \
                            --password-stdin

                        echo "Tagging backend image..."

                        docker tag habit-tracker-ci-backend:latest \
                            "$BACKEND_IMAGE:$BUILD_NUMBER"

                        docker tag habit-tracker-ci-backend:latest \
                            "$BACKEND_IMAGE:latest"

                        echo "Tagging frontend image..."

                        docker tag habit-tracker-ci-frontend:latest \
                            "$FRONTEND_IMAGE:$BUILD_NUMBER"

                        docker tag habit-tracker-ci-frontend:latest \
                            "$FRONTEND_IMAGE:latest"

                        echo "Pushing backend images..."

                        docker push "$BACKEND_IMAGE:$BUILD_NUMBER"
                        docker push "$BACKEND_IMAGE:latest"

                        echo "Pushing frontend images..."

                        docker push "$FRONTEND_IMAGE:$BUILD_NUMBER"
                        docker push "$FRONTEND_IMAGE:latest"

                        echo "Docker Hub publishing completed!"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Habit Tracker CI and Docker Hub publishing completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
