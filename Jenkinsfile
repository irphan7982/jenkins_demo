pipeline {
  agent any
  environment {
    APP = "hello-world"
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build') {
      steps {
        echo "Building ${env.APP}"
        sh 'mkdir -p build && echo "version 1" > build/version.txt'
      }
    }
    stage('Test') {
      steps {
        echo "Running quick tests"
        sh '[ -f build/version.txt ] || (echo "no build" && exit 1)'
      }
    }
    stage('Archive') {
      steps {
        archiveArtifacts artifacts: 'build/**', fingerprint: true
      }
    }
  }
  post {
    success { echo "Pipeline succeeded" }
    failure { echo "Pipeline failed" }
  }
}

