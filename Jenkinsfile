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

    stage('Run Python') {
      steps {
        sh 'python3 --version || python --version'
        sh 'python3 main.py || python main.py'
      }
    }
  }
}
