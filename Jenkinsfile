pipeline {
    agent {
        label 'python-agent'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                container('python') {
                    sh 'poetry install --no-interaction --no-root'
                }
            }
        }

        stage('Build') {
            steps {
                container('python') {
                    sh 'poetry build'
                }

                archiveArtifacts artifacts: 'dist/*',
                                 fingerprint: true
            }
        }
    }
}
