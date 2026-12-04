pipeline {
    agent any

    

    environment {
        AWS_DEFAULT_REGION = "us-east-1"
        S3_BUCKET = "raj04.12"
        //GIT_REPO = "https://github.com/Anish-RS/RTN-Anish-Timbers.git"
        SECRET_ID = "aws-cred"
        
    }

    stages {
        stage('Checkout') {
            steps {
                deleteDir()
                git branch: "main",
                    url: "https://github.com/kathiresankiaq-7/kathir-RTN-Timbers.git"
                    //credentialsId: 'git-cred'  // Use your Git repo deploy key
                    
            }
        }
        
        stage('Build React App') {
            steps {
                sh '''
                  npm install
                  npm run build
                '''
            }
        }
        stage('Deploy to S3') {
            steps {
                sh '''
                aws sts get-caller-identity
                aws s3 sync dist/ s3://${S3_BUCKET}/ \
                    --delete \
                    --exact-timestamps 
               echo " Deployment completed successfully"    
                        '''
            }
        }
                
    }
}
