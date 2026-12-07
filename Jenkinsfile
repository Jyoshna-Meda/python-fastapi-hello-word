pipeline {
    agent {
        label 'python-agent'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                container('python') {
                    sh '''
                        python -m pip install --user poetry==1.1.13

                        export PATH="$HOME/.local/bin:$PATH"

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
