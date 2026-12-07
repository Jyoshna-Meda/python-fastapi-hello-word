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

                        poetry run pytest tests --cov=src
                    '''
                }
            }
        }
    }
}
