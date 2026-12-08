pipeline {

    agent any

    tools {
        nodejs 'NodeJS'
    }

    environment {
        AWS_REGION    = 'ap-northeast-2'
        S3_BUCKET     = 'site-bucket-kiaq'
        CLOUDFRONT_ID = 'E47BCC5J1HPSX'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'porchelvan',
                    url:    'https://github.com/porchelvan33/Assesment-frontend1.git'
            }
        }

        stage('Install') {
            steps {
                    sh 'npm ci'
                }
        }

        stage('SonarQube') {
            steps {
                    withSonarQubeEnv('SonarQube') {
                        script {
                            def scanner = tool 'SonarScanner'
                            sh """
                                ${scanner}/bin/sonar-scanner \\
                                -Dsonar.projectKey=Assesment-front \\
                                -Dsonar.sources=. \\
                                -Dsonar.exclusions=node_modules/**,dist/**
                            """
                        }
                    }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build') {
            steps {
                    sh 'npm run build'
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId:  'aws-credentials',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {

                    script {
                        sh '''
                            aws s3 sync dist/ s3://$S3_BUCKET/ \\
                            --delete \\
                            --region $AWS_REGION
                        '''
                    }

                    sh '''
                        aws cloudfront create-invalidation \\
                        --distribution-id $CLOUDFRONT_ID \\
                        --paths "/*"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '================================='
            echo 'DEPLOYMENT SUCCESSFUL'
            echo 'Frontend updated successfully!'
            echo '================================='
        }

        failure {
            echo '================================='
            echo 'DEPLOYMENT FAILED'
            echo 'Check Jenkins Console Output.'
            echo '================================='
        }
    }
}   
