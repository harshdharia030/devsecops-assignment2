pipeline{
    agent any

    stages{
        stage('Clone Repo'){
           steps{
                git 'https://github.com/harshdharia030/devsecops-assignment2.git'
           }
        }
        stage('Build Docker Image'){
           steps{
               script{
                   docker.build('mywebapp')
               }
                
           }
        }
        stage('Run Docker Container'){
           steps{
               sh 'docker rm -f static-site || true'
                sh 'docker run -d --name static-site -p 8081:80 mywebapp || true'
           }
        }
    }
}
