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
        APP_NAME = 'python-fastapi'

        POETRY_VERSION = '1.1.13'
        POETRY_VIRTUALENVS_IN_PROJECT = 'true'
        POETRY_NO_INTERACTION = '1'

        SONAR_PROJECT_KEY = 'python-fastapi'

        NEXUS_URL = 'http://10.0.1.6:30704'
        NEXUS_REPO = 'pypi-internal'

        HARBOR_REGISTRY = '10.0.1.6:30083'
        HARBOR_PROJECT = 'ci-sub-b344873066'

        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE_NAME = "${HARBOR_REGISTRY}/${HARBOR_PROJECT}/${APP_NAME}"
    }

    stages {

        stage('Build') {
            steps {
                container('python') {

                    // Install Poetry and dependencies
                    sh '''
                        python --version

                        python -m pip install --user \
                            poetry==$POETRY_VERSION

                        export PATH="$HOME/.local/bin:$PATH"

                        poetry --version

                        poetry config virtualenvs.in-project true

                        # Fix PyYAML-Cython compatibility
                        CONSTRAINT_FILE=$(mktemp)
                        trap 'rm -f "$CONSTRAINT_FILE"' EXIT

                        echo 'Cython<3.0' > "$CONSTRAINT_FILE"

                        export PIP_CONSTRAINT="$CONSTRAINT_FILE"
                        export PIP_BUILD_CONSTRAINT="$CONSTRAINT_FILE"

                        poetry install --no-interaction --no-root

                        # Fix Pydantic-Python 3.11 compatibility
                        poetry run python -m pip install \
                            "pydantic>=1.10.13,<2"

                        # Verify dependency compatibility
                        poetry run python -m pip check

                        poetry run python -c "import fastapi; import pydantic; print('FastAPI:', fastapi.__version__); print('Pydantic:', pydantic.__version__)"
                    '''

                    // Execute Python unit tests
                    sh '''
                        export PATH="$HOME/.local/bin:$PATH"

                        mkdir -p reports

                        poetry run pytest tests \
                            --cov=src \
                            --cov-report=xml:coverage.xml \
                            --junitxml=reports/junit.xml
                    '''

                    // Generate Python packages
                    sh '''
                        export PATH="$HOME/.local/bin:$PATH"

                        rm -rf dist/

                        poetry build

                        ls -lh dist/
                    '''
                }
            }

            post {
                always {
                    junit testResults: 'reports/junit.xml',
                          allowEmptyResults: true

                    archiveArtifacts artifacts: 'dist/*,coverage.xml',
                                     fingerprint: true,
                                     allowEmptyArchive: true
                }
            }
        }

        stage('Security') {
            steps {
                script {
                    def scannerHome = tool 'sonar-scanner'

                    withSonarQubeEnv('sonar-server') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                                -Dsonar.projectName=${APP_NAME} \
                                -Dsonar.sources=src \
                                -Dsonar.tests=tests \
                                -Dsonar.python.version=3.10,3.11 \
                                -Dsonar.python.coverage.reportPaths=coverage.xml \
                                -Dsonar.exclusions=**/.venv/**,**/dist/**
                        """
                    }
                }

                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Artifact Publishing') {
            steps {
                container('python') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'nexus-credentials',
                            usernameVariable: 'TWINE_USERNAME',
                            passwordVariable: 'TWINE_PASSWORD'
                        )
                    ]) {
                        sh '''
                            python -m pip install --user twine

                            python -m twine check dist/*

                            python -m twine upload \
                                --non-interactive \
                                --repository-url "$NEXUS_URL/repository/$NEXUS_REPO/" \
                                dist/*
                        '''
                    }
                }
            }
        }

        stage('Containerization') {
            steps {
                container('kaniko') {
                    withCredentials([
                        usernamePassword(
                            credentialsId: 'harbor-credentials',
                            usernameVariable: 'HARBOR_USER',
                            passwordVariable: 'HARBOR_PASS'
                        )
                    ]) {
                        sh '''
                            set +x

                            mkdir -p /kaniko/.docker

                            AUTH=$(printf '%s:%s' \
                                "$HARBOR_USER" \
                                "$HARBOR_PASS" | base64 | tr -d '\\n')

                            printf '{"auths":{"%s":{"auth":"%s"}}}' \
                                "$HARBOR_REGISTRY" "$AUTH" \
                                > /kaniko/.docker/config.json

                            trap 'rm -f /kaniko/.docker/config.json' EXIT

                            /kaniko/executor \
                                --context "$WORKSPACE" \
                                --dockerfile "$WORKSPACE/Dockerfile" \
                                --destination "$IMAGE_NAME:$IMAGE_TAG" \
                                --insecure
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Python CI pipeline completed successfully!'
            echo "Docker Image: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo 'Python CI pipeline failed.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
