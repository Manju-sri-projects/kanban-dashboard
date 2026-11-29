pipeline {
  agent any

  environment {
    IMAGE     = 'manjusriarjunan/kanban'
    CONTAINER = 'kanban'
    APP_PORT  = '80'
  }

  options { timestamps() }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        sh 'rm -f .prev_image'
        script {
          env.GIT_SHA = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
        }
      }
    }

    stage('Build Image') {
      steps {
        sh 'docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:${GIT_SHA} .'
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                          usernameVariable: 'DH_USER',
                                          passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker push ${IMAGE}:${BUILD_NUMBER}
            docker push ${IMAGE}:${GIT_SHA}
            docker logout
          '''
        }
      }
    }

    stage('Deploy') {
      steps {
        sh '''
          docker inspect -f '{{.Config.Image}}' ${CONTAINER} > .prev_image 2>/dev/null || true
          docker rm -f ${CONTAINER} || true
          docker run -d --name ${CONTAINER} \
            -p ${APP_PORT}:8080 \
            --memory 256m --cpus 0.5 \
            --restart unless-stopped \
            ${IMAGE}:${BUILD_NUMBER}
        '''
      }
    }

    stage('Health Check') {
      steps {
        sh '''
          for i in $(seq 1 20); do
            STATUS=$(docker inspect -f '{{.State.Health.Status}}' ${CONTAINER} 2>/dev/null || echo none)
            CODE=$(curl -s -o /dev/null -w '%{http_code}' http://localhost:${APP_PORT} || true)
            echo "Attempt $i: health=$STATUS http=$CODE"
            if [ "$STATUS" = "healthy" ] && [ "$CODE" = "200" ]; then
              echo "Deployment healthy"
              exit 0
            fi
            sleep 5
          done
          echo "Health check failed"
          exit 1
        '''
      }
    }
  }

  post {
    success {
      echo "SUCCESS: ${IMAGE}:${BUILD_NUMBER} (${GIT_SHA}) is live"
    }
    failure {
      sh '''
        echo "FAILED: rolling back"
        if [ -s .prev_image ]; then
          PREV=$(cat .prev_image)
          docker rm -f ${CONTAINER} || true
          docker run -d --name ${CONTAINER} -p ${APP_PORT}:8080 \
            --memory 256m --cpus 0.5 --restart unless-stopped $PREV
          echo "Rolled back to $PREV"
        else
          echo "No previous version to roll back to"
        fi
      '''
    }
    always {
      sh 'docker image prune -f || true'
    }
  }
}