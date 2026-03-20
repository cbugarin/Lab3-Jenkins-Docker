pipeline {
    agent any
    environment {
        // This is your Docker Hub repository name
        DOCKER_REPO = 'cbugarin/lab3-webapp' 
    }
    stages {
        stage('Check out') { // [cite: 17]
            steps {
                checkout scm
            }
        }
        stage('Build maven project') { // [cite: 18]
            steps {
                // This builds the .war file from your Lab 2 code
                sh 'mvn clean package' 
            }
        }
        stage('Docker login') { // [cite: 20]
            steps {
                // 'docker-hub-credentials' MUST match the ID you set in Jenkins browser
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'PASS', usernameVariable: 'USER')]) {
                    sh "docker login -u ${USER} -p ${PASS}"
                }
            }
        }
        stage('Docker build') { // [cite: 21]
            steps {
                sh "docker build -t ${DOCKER_REPO}:latest ."
            }
        }
        stage('Docker push') { // [cite: 22]
            steps {
                sh "docker push ${DOCKER_REPO}:latest"
            }
        }
    }
}