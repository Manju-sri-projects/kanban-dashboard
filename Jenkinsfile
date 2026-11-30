pipeline {
    agent any

    environment {
        IMAGE = "manjusriarjunan/kanban"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE}:${BUILD_NUMBER} -t ${IMAGE}:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE}:${BUILD_NUMBER}
                        docker push ${IMAGE}:latest
                    '''
                }
            }
        }

        stage('Blue-Green Deploy & Health Check') {
            steps {
                sh '''
                    set -e

                    # 1. Detect live container and pick standby slot
                    if docker ps --format '{{.Names}}' | grep -q '^kanban-blue$'; then
                        OLD_CONTAINER="kanban-blue"
                        NEW_CONTAINER="kanban-green"
                        NEW_PORT=8082
                    else
                        OLD_CONTAINER="kanban-green"
                        NEW_CONTAINER="kanban-blue"
                        NEW_PORT=8081
                    fi

                    echo "Live: ${OLD_CONTAINER} | Starting standby: ${NEW_CONTAINER} on port ${NEW_PORT}"

                    # 2. Start new container alongside old one
                    docker rm -f ${NEW_CONTAINER} 2>/dev/null || true
                    docker run -d --name ${NEW_CONTAINER} \
                        -p 127.0.0.1:${NEW_PORT}:8080 \
                        --memory 256m --cpus 0.5 \
                        --restart unless-stopped \
                        ${IMAGE}:${BUILD_NUMBER}

                    # 3. Health-check new container BEFORE routing traffic
                    HEALTHY=0
                    for i in $(seq 1 20); do
                        STATUS=$(docker inspect -f '{{.State.Health.Status}}' ${NEW_CONTAINER} 2>/dev/null || echo none)
                        CODE=$(curl -s -o /dev/null -w '%{http_code}' http://127.0.0.1:${NEW_PORT} || true)
                        echo "Attempt $i/20: health=$STATUS, http=$CODE"
                        if [ "$STATUS" = "healthy" ] && [ "$CODE" = "200" ]; then
                            HEALTHY=1
                            break
                        fi
                        sleep 5
                    done

                    if [ "$HEALTHY" -ne 1 ]; then
                        echo "Health check failed! Removing ${NEW_CONTAINER}; ${OLD_CONTAINER} stays live."
                        docker rm -f ${NEW_CONTAINER} || true
                        exit 1
                    fi

                    # 4. Switch Nginx traffic to new container
                    echo "upstream kanban_active { server 127.0.0.1:${NEW_PORT}; }" > /etc/nginx/conf.d/kanban-upstream.conf
                    sudo nginx -t
                    sudo nginx -s reload
                    echo "Switched traffic to ${NEW_CONTAINER} on port ${NEW_PORT}"

                    # 5. Stop and remove old container only after traffic switch
                    if docker ps -a --format '{{.Names}}' | grep -q "^${OLD_CONTAINER}$"; then
                        docker stop -t 10 ${OLD_CONTAINER}
                        docker rm ${OLD_CONTAINER}
                        echo "Stopped and removed old container ${OLD_CONTAINER}"
                    fi
                '''
            }
        }
    }

    post {
        always {
            sh "docker image prune -f || true"
        }
    }
}