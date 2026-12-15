```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out Java project'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Compiling Java application'
                bat 'javac app'
                bat 'javac app.test'
            }
        }

        stage('Test') {
            steps {
                echo 'Running Java tests'
                bat 'java apptest'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Java application'
                bat 'java app'
            }
        }
    }

    post {
        success {
            echo 'CI pipeline completed successfully'
        }

        failure {
            echo 'CI pipeline failed'
        }
    }
}
```
