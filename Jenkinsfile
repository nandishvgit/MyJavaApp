pipeline {
    agent any

    tools {
        maven 'Maven 3.9.11' // Ensure this matches your Jenkins Maven tool name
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
                withCredentials([usernamePassword(credentialsId: 'tomcat-creds', usernameVariable: 'TOMCAT_USER', passwordVariable: 'TOMCAT_PASS')]) {
                    sh '''
                        curl -v -u $TOMCAT_USER:$TOMCAT_PASS -T target/*.war "http://65.0.5.80/manager/text/deploy?path=/MyJavaApp&update=true"
                    '''
                }
            }
        }
    }
}
