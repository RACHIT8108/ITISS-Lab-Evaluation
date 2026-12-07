pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "rachit8108/my-python-app"
        IMAGE_TAG = "v1"
        CONTAINER_NAME = "jenkins-python-app"
    }

    stages {
        stage('1. GitHub Source Code Checkout') {
            steps {
                echo "=== Stage 1: Checking out code from GitHub ==="
                git branch: 'main',
                    url: 'https://github.com/RACHIT8108/ITISS-Lab-Evaluation.git'
                dir_check()
            }
        }

        stage('2. Python Code Validation') {
            steps {
                echo "=== Stage 2: Validating Python code ==="
                bat '''
                python --version
                python -m py_compile app.py
                echo Python syntax validation passed.
                '''
            }
        }

        stage('3. Docker Image Build') {
            steps {
                echo "=== Stage 3: Building Docker image ==="
                bat '''
                docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .
                docker images %DOCKER_IMAGE%
                '''
            }
        }

        stage('4. Docker Image Push to Docker Hub') {
            steps {
                echo "=== Stage 4: Pushing Docker image to Docker Hub ==="
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    bat '''
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    docker push %DOCKER_IMAGE%:%IMAGE_TAG%
                    docker logout
                    '''
                }
            }
        }

        stage('5. Application Deployment') {
            steps {
                echo "=== Stage 5: Deploying application container ==="
                bat '''
                docker rm -f %CONTAINER_NAME% 2>nul || exit 0
                docker run -d --name %CONTAINER_NAME% -p 5001:5000 %DOCKER_IMAGE%:%IMAGE_TAG%
                '''
            }
        }

        stage('6. Build Verification') {
            steps {
                echo "=== Stage 6: Verifying deployed container and build ==="
                bat '''
                timeout /t 2 /nobreak >nul
                docker ps -f name=%CONTAINER_NAME%
                docker logs %CONTAINER_NAME%
                '''
            }
        }
    }
}

def dir_check() {
    if (isUnix()) {
        sh 'ls -la'
    } else {
        bat 'dir'
    }
}
