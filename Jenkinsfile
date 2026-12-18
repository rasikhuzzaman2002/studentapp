pipeline {
    agent any
    stages {
        stage('--clean--') {
            steps {
                sh 'mvn clean'
            }
        }
        stage('--compile--') {
            steps {
                sh 'mvn compile'
            }
        }
        stage('--test--') {
            steps {
                sh 'mvn test'
            }
        }
        stage('--package--') {
            steps {
                sh 'mvn package'
            }
        }
        stage('--install--') {
            steps {
                sh 'mvn install'
            }
        }
        stage('--deploy--') {
            steps {
                sh 'cp target/*.war /var/lib/tomcat10/webapps/student-app.war'
            }
        }
    }
}
