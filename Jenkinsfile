// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v2)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: python-pipeline (python_pipeline) | Mode: SingleBranch | Branch: main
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
    PIPELINE_NAME = "python-pipeline"
    PIPELINE_MODE = "SingleBranch"
    TARGET_BRANCH = "main"
    SONARQUBE_SERVER = "sonar-server"
    SONAR_TOKEN = credentials('sonarqube-token')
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

    // Branch Stage for "main"
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        withSonarQubeEnv('sonar-server') {
          withEnv(["PATH+SONAR=${tool 'SonarScanner'}/bin"]) {
            sh 'sonar-scanner -Dsonar.projectKey=my-service-key -Dsonar.projectName="My Service" -Dsonar.sources=.'
          }
        }
        // Step: SonarQube Quality Gate (QualityGate)
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }
  }

  post {
    always {
      echo "Completed python-pipeline on branch main (Config v2)"
    }
  }
}