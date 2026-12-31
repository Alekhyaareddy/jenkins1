
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                bat 'docker build -t myyy .'
            }
        }

        stage('Run Container') {
            steps {
                bat 'docker run -d -p 5000:5000 --name cont myyy'
            }
        }

        stage('Stop Container') {
            steps {
                bat 'docker stop cont'
            }
        }
    }
}
