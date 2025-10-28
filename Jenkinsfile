pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
                git branch: 'main', url: 'https://github.com/ArpitaKadtane/demo.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Deploy to Tomcat Container') {
           steps {
    sh '''
    docker stop myapp-container || true
    docker rm myapp-container || true
    docker run -d -p 8082:8080 --name myapp-container myapp:latest
    '''
}

        }
    }
}
