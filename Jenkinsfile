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
    }
}
