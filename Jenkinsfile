pipeline {
    agent any
    tools{
      maven "mymaven"
    } 

    stages {
        stage('code') {
            steps {
               git 'https://github.com/iamyasodapuli/one.git'
            }
        }
        stage('build'){
            steps{
                 sh 'mvn clean package'
            }
        }
        stage('build image'){
            steps{
                sh 'docker build -t app:v1.0 .'
            }
        }
        stage('run container'){
            steps{
                sh 'docker run -d --name mycont -p 1111:8080 app:v1.0 '
            }
        }
    }
}
