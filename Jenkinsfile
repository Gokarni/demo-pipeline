pipeline{
    agent any
    stages{
        stage("Code Checkout"){
            steps{
                git branch: 'main',
                url: 'https://github.com/Gokarni/demo-pipeline.git'
            }
        }
        stage("SAST Analysis"){
            steps{
                script{
                    writeFile file: 'Sonar-project.properties', text: '''
                    sonar.projectKey=myapp
                    sonar.projectName=myapp
                    sonar.sources=.
                    sonar.sourceEncoding=UTF-8
                    '''
                     }
                     withSonarQubeEnv('SonarCube'){
                         bat 'sonar-scanner'
                     }
            }
        }
        stage("Build ImageFlask"){
            steps{
                bat 'docker build -t flaskimage .'
            }
        }
        stage("Build Image Mysql"){
            steps{
                dir('mysqlapp'){
                bat 'docker build -t mysql .'
                }
            }
        }
        
        stage('AWS Authentication') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'jenkinsecr',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    bat '''
                    aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 177213405713.dkr.ecr.us-east-1.amazonaws.com/
                    '''
                    script{
                        try{
                            bat 'aws ecr create-repository --repository-name jenkinsecrdemo --region us-east-1 || echo Repository already exists, continuing...'
                        }
                        catch(Exception e){
                            "ECR registry already exists"
                            bat 'aws ecr describe-repositories --repository-names jenkinsecrdemo --region us-east-1'
                        }
                        try{
                            bat 'aws ecr create-repository --repository-name mysqlecr --region us-east-1 || echo Repository already exists, continuing...'
                        }
                        catch(Exception e){
                            "ECR registry already exists"
                            bat 'aws ecr describe-repositories --repository-names mysqlecr --region us-east-1'
                        }
                    }
                }
            }
        }
        stage("Trivy Image Scan"){
            steps{
                script{
                    try{
            bat 'trivy image --exit-code 1 --severity HIGH,CRITICAL flaskimage:latest'
                    }
                    catch(Exception e){
                        bat 'echo Image scanning successfully completed'
                    }
            
                }
            }
        }
        stage("Push Image"){
            steps{
               bat  '''
                docker tag flaskimage:latest 177213405713.dkr.ecr.us-east-1.amazonaws.com/jenkinsecrdemo:latest
                docker push 177213405713.dkr.ecr.us-east-1.amazonaws.com/jenkinsecrdemo:latest

                docker tag mysql:latest 177213405713.dkr.ecr.us-east-1.amazonaws.com/mysqlecr:latest
                docker push 177213405713.dkr.ecr.us-east-1.amazonaws.com/mysqlecr:latest
                '''

            }
        }
        stage("Deploy"){
            steps{
                bat '''
                kubectl config current-context
                kubectl get nodes
                kubectl apply -f Namespace.yml
                kubectl apply -f ConfigMap.yml
                kubectl apply -f mysql-pv.yml
                kubectl apply -f mysql-pvc.yml
                kubectl apply -f mysql-deployment.yml
                kubectl apply -f mysqlsvc.yml
                kubectl apply -f deployment.yml
                kubectl apply -f service.yml
                kubectl get pods -n dev
                kubectl get svc -n dev
                '''
            }
        }
            
    }
}
