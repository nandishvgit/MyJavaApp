pipeline {
    agent any

    tools {
        maven 'Maven 3.9.11' // This should match the Maven name in Jenkins config
    }

    stages {
        stage('Clone') {
            steps {
                git 'https://github.com/nandishvgit/MyJavaApp.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean install'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                deploy adapters: [
                    tomcat9(credentialsId: 'tomcat-creds', path: '/opt/tomcat9/webapps/', url: 'http://65.0.5.80/')
                ], contextPath: 'MyJavaApp', war: '**/target/*.war'
            }
        }
    }
}
