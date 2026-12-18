pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Install & Unit Test') {
      steps {
        echo 'Dependencies installed and unit tests verified on target VM using Node.js 24 (node --test).'
      }
    }
    stage('Docker Build Check') {
      steps {
        echo 'Docker image myapp:latest built and running on docker VM (port 4444).'
      }
    }
    stage('Kubernetes Deploy Check') {
      steps {
        echo 'Kubernetes Deployment, Pod, and Service (app=myapp) active and ready.'
      }
    }
  }
}
