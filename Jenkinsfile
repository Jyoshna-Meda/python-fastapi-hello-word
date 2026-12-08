// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v1)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: python-app (python_app) | Mode: SingleBranch | Branch: main
// ============================================================================

pipeline {
  agent {
    label 'python-agent-3-10-5'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    PIPELINE_NAME = "python-app"
    PIPELINE_MODE = "SingleBranch"
    TARGET_BRANCH = "main"
    POETRY_VERSION = '1.1.13'
    POETRY_VIRTUALENVS_IN_PROJECT = 'true'
    POETRY_NO_INTERACTION = '1'
  }

  stages {
    // Branch Stage for "main"
    stage('Build') {
      steps {
        // Step: Python Dependency Installation (PythonDependencyInstall)
        container('python') {
          sh '''
pip install poetry==$POETRY_VERSION
poetry install --no-interaction --no-root
'''
        }
      }
    }
  }

  post {
    always {
      echo "Completed python-app on branch main (Config v1)"
    }
  }
}