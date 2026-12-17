pipeline {
  agent any
  environment {
    IMAGE_NAME = "YOUR_DOCKERHUB_USERNAME/jenkins_CICD"
    TAG = "${BUILD_NUMBER}"
  }
  stages {
    stage('Checkout') {
      steps {
        git branch: 'main',
            url: 'https://github.com/YOUR_GITHUB_USERNAME/jenkins_CICD.git'
      }
    }
    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE_NAME:$TAG .'
        sh 'docker tag $IMAGE_NAME:$TAG $IMAGE_NAME:latest'
      }
    }
    stage('Push Image') {
      steps {
        withCredentials([usernamePassword(
          credentialsId: 'dockerhub',
          usernameVariable: 'DOCKER_USER',
          passwordVariable: 'DOCKER_PASS'
        )]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push $IMAGE_NAME:$TAG
            docker push $IMAGE_NAME:latest
            docker logout
          '''
        }
      }
    }
    stage('Deploy') {
      steps {
        sh '''
          docker stop jenkins_CICD || true
          docker rm jenkins_CICD || true
          docker pull $IMAGE_NAME:latest
          docker run -d \
            --name jenkins_CICD \
            -p 80:80 \
            --restart unless-stopped \
            $IMAGE_NAME:latest
        '''
      }
    }
  }
}