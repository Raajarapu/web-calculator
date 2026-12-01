pipeline {
    agent any

    tools {
        maven 'maven'
    }

    environment {
        AWS_REGION = "ap-south-1"
        AWS_ACCOUNT_ID = "516311263965"
        ECR_REPO = "web-calculator"

        IMAGE = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}"
    }

    stages {

        stage('SCM') {
            steps {
                git branch: 'main',
                url: 'https://github.com/ddevsec-blip/web-calculator.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage("quality-analysis") {
            steps {
                withSonarQubeEnv(
                    installationName: 'sonar',
                    credentialsId: 'sonar-token'
                ) {
                    sh '''
                        mvn org.sonarsource.scanner.maven:sonar-maven-plugin:sonar
                    '''
                }
            }
         stage('Quality Gate') {
            steps {
                timeout(time: 1, unit: 'HOURS') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }
        stage("publish-to-nexus") {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'nexus',
            usernameVariable: 'NEXUS_USERNAME',
            passwordVariable: 'NEXUS_PASSWORD'
        )]) {
            sh '''
                mvn deploy -s settings.xml
            '''
        }
    }
}

        stage('Docker Image Build') {
            steps {
                sh '''
                docker build -t $IMAGE:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                aws ecr get-login-password --region $AWS_REGION | \
                docker login --username AWS --password-stdin \
                $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com

                docker push $IMAGE:${BUILD_NUMBER}
                '''
            }
        }

    }
}
