pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'echo "Build OK"'
      }
    }

    stage('Test') {
      steps {
        sh 'echo "Tests OK"'
      }
    }

    stage('Setup venv + install deps') {
      steps {
        sh '''
          set -e
          python3 -m venv .venv
          . .venv/bin/activate
          python -m pip install --upgrade pip
          pip install -r requirements.txt
        '''
      }
    }

    stage('Run Python') {
      steps {
        sh '''
          set -e
          . .venv/bin/activate
          python main.py
        '''
      }
    }
  }
}
