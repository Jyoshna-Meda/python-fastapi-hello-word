pipeline {
    agent {
        label 'python-agent'
    }

    environment {
        POETRY_VIRTUALENVS_IN_PROJECT = 'true'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                container('python') {
                    sh '''
                        python --version

                        python -m pip install --user poetry==1.1.13

                        export PATH="$HOME/.local/bin:$PATH"

                        poetry --version

                        poetry install --no-interaction --no-root
                    '''
                }
            }
        }

        stage('Build') {
            steps {
                container('python') {
                    sh '''
                        export PATH="$HOME/.local/bin:$PATH"

                        poetry build
                    '''
                }
            }
        }
    }
}
