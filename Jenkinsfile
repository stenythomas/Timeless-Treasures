pipeline {
  agent any

  options {
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  environment {
    AWS_REGION   = 'ap-south-1'
    ECR_REGISTRY = '658469473117.dkr.ecr.ap-south-1.amazonaws.com'
    IMAGE        = "${ECR_REGISTRY}/timeless_treasure"
    TAG          = "${BUILD_NUMBER}"
  }

  stages {
    stage('Checkout Code') {
      steps {
        echo "Checking out branch main, build #${BUILD_NUMBER}"
        checkout scm
      }
    }

    stage('SonarQube Analysis') {
      steps {
        echo 'Running SonarQube code quality analysis'
        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
          sh '''
            docker run --rm --network host -v "$PWD:/usr/src" \
              -e SONAR_HOST_URL=http://localhost:9000 -e SONAR_TOKEN=$SONAR_TOKEN \
              sonarsource/sonar-scanner-cli
          '''
        }
      }
    }

    stage('Login to ECR') {
      steps {
        echo 'Logging in to AWS ECR'
        withCredentials([usernamePassword(credentialsId: 'aws-creds',
                         usernameVariable: 'AWS_ACCESS_KEY_ID',
                         passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
          sh '''
            aws ecr get-login-password --region $AWS_REGION | \
              docker login --username AWS --password-stdin $ECR_REGISTRY
          '''
        }
      }
    }

    stage('Build & Push Image') {
      steps {
        echo "Building and pushing ${IMAGE}:${TAG}"
        sh '''
          docker build -t $IMAGE:$TAG .
          docker push $IMAGE:$TAG
        '''
      }
    }

    stage('Update Manifest') {
      steps {
        echo "Updating k8s/deployment.yaml to image tag ${TAG}"
        withCredentials([usernamePassword(credentialsId: 'github-creds',
                         usernameVariable: 'GIT_USER', passwordVariable: 'GIT_TOKEN')]) {
          sh '''
            sed -i "s|image: .*timeless_treasure:.*|image: $IMAGE:$TAG|" k8s/deployment.yaml
            git config user.email "jenkins@local"
            git config user.name "jenkins"
            git add k8s/deployment.yaml
            git commit -m "Update image to $TAG" || echo "nothing to commit"
            git push https://$GIT_USER:$GIT_TOKEN@github.com/stenythomas/Timeless-Treasures.git HEAD:main
          '''
        }
      }
    }
  }

  post {
    success {
      echo "Pipeline succeeded: ${IMAGE}:${TAG} pushed and manifest updated"
    }
    failure {
      echo 'Pipeline failed. Check the Console Output for the first red stage'
    }
    always {
      sh 'docker logout $ECR_REGISTRY || true'
    }
  }
}
