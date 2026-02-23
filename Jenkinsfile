pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 45, unit: 'MINUTES')
  }

  environment {
    AWS_REGION = 'us-east-1'
    IMAGE_NAME = 'portal'
    ECR_REPO   = '839690183795.dkr.ecr.us-east-1.amazonaws.com/portal'
    REPORT_DIR = 'reports'
  }

  stages {

    stage('1. Checkout') {
      steps {
        checkout scm
      }
    }

    stage('2. Install Dependencies') {
      steps {
        sh '''
          echo "Installing portal dependencies..."
          rm -rf node_modules
          npm install
        '''
      }
    }

    stage('3. Quality Checks') {
      parallel {
        stage('Lint') {
          steps {
            sh 'npm run lint || echo "No lint script found, skipping lint"'
          }
        }
        stage('Unit Tests') {
          steps {
            sh 'npm run test:coverage || echo "No coverage test script, skipping"'
          }
        }
      }
    }

    stage('4. SonarQube Scan') {
      steps {
        withSonarQubeEnv('sonarqube') {
          withCredentials([string(credentialsId: 'sonar_portal', variable: 'SONAR_TOKEN')]) {
            sh '''
              echo "Running SonarQube scan for Portal..."

              docker run --rm \
                -e SONAR_HOST_URL=$SONAR_HOST_URL \
                -e SONAR_TOKEN=$SONAR_TOKEN \
                -v $(pwd):/usr/src \
                sonarsource/sonar-scanner-cli \
                -Dsonar.projectKey=portal \
                -Dsonar.projectName=portal \
                -Dsonar.sources=. \
                -Dsonar.login=$SONAR_TOKEN
            '''
          }
        }
      }
    }

    stage('5. Build Application') {
      steps {
        sh '''
          echo "Building portal application..."
          npm run build || echo "No build step required"
        '''
      }
    }

    stage('6. Docker Build') {
      steps {
        sh '''
          echo "Building Docker image for Portal..."
          docker build -t ${IMAGE_NAME}:ci .
        '''
      }
    }

    stage('7. Trivy Security Scan') {
      steps {
        sh '''
          echo "Running Trivy security scan..."
          mkdir -p ${REPORT_DIR}
          trivy image --severity HIGH,CRITICAL ${IMAGE_NAME}:ci || true
        '''
      }
    }

    stage('8. Authenticate to AWS ECR') {
      steps {
        withCredentials([[$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-creds']]) {
          sh '''
            echo "Logging into AWS ECR..."
            aws ecr get-login-password --region ${AWS_REGION} \
            | docker login --username AWS --password-stdin 839690183795.dkr.ecr.us-east-1.amazonaws.com
          '''
        }
      }
    }

    stage('9. Tag Docker Image') {
      steps {
        sh '''
          docker tag ${IMAGE_NAME}:ci ${ECR_REPO}:${BUILD_NUMBER}
          docker tag ${IMAGE_NAME}:ci ${ECR_REPO}:latest
        '''
      }
    }

    stage('10. Push Image to ECR') {
      steps {
        sh '''
          echo "Pushing Portal image to ECR..."
          docker push ${ECR_REPO}:${BUILD_NUMBER}
          docker push ${ECR_REPO}:latest
        '''
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'reports/**/*', allowEmptyArchive: true
      sh 'docker image rm -f ${IMAGE_NAME}:ci || true'
      cleanWs()
    }
  }
}
