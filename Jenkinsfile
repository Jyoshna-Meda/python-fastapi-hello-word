pipeline {
    agent {
        label 'python-agent'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 60, unit: 'MINUTES')
    }

    environment {
        POETRY_VERSION = '1.1.13'
        POETRY_VIRTUALENVS_IN_PROJECT = 'true'
        POETRY_NO_INTERACTION = '1'

        IMAGE_NAME = 'ci-sub-b344873066/python-fastapi'
        IMAGE_TAG = "${BUILD_NUMBER}"
        HARBOR_URL = '10.0.1.6:30083'
        HARBOR_CREDENTIALS = 'harbor-credentials'
    }

    stages {

        stage('Install Dependencies') {
            steps {
                container('python') {
                    sh '''
                        python --version

                        python -m pip install --user poetry==$POETRY_VERSION

                        export PATH="$HOME/.local/bin:$PATH"

                        poetry --version

                        poetry install --no-interaction --no-root
                    '''
                }
            }
        }

        stage('Unit Tests') {
            steps {
                container('python') {
                    sh '''
                        export PATH="$HOME/.local/bin:$PATH"

                        poetry run pytest tests \
                            --cov=src \
                            --cov-report=xml:coverage.xml
                    '''
                }
            }
        }

        stage('SonarQube Scan') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'

                    withSonarQubeEnv('sonar-server') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=python-fastapi \
                                -Dsonar.projectName=python-fastapi \
                                -Dsonar.sources=src \
                                -Dsonar.tests=tests \
                                -Dsonar.python.version=3.10 \
                                -Dsonar.python.coverage.reportPaths=coverage.xml \
                                -Dsonar.exclusions=**/.venv/**
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Containerization') {
            steps {
                container('kaniko') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'harbor-credentials',
                            usernameVariable: 'DOCKER_USER',
                            passwordVariable: 'DOCKER_PASS'
                        )
                    ]) {
                        sh '''
                            set +x

                            mkdir -p /kaniko/.docker

                            AUTH=$(printf '%s:%s' "$DOCKER_USER" "$DOCKER_PASS" | base64 | tr -d '\\n')

                            printf '{"auths":{"%s":{"auth":"%s"}}}\\n' "$HARBOR_URL" "$AUTH" > /kaniko/.docker/config.json

                            trap 'rm -f /kaniko/.docker/config.json' EXIT

                            /kaniko/executor \
                                --dockerfile=Dockerfile \
                                --context=. \
                                --cache=true \
                                --destination=$HARBOR_URL/$IMAGE_NAME:$IMAGE_TAG \
                                --insecure
                        '''
                    }
                }
            }
        }
    }
}
