pipeline {
    agent any
    tools{
        maven 'maven'
    }

    stages {
        stage('clone stage') {
            steps {
                git branch: 'main', url: 'https://github.com/jaiswaladi246/Petclinic.git'
            }
        }
        stage('compile satge') {
            steps{
                sh 'mvn clean compile'
            }
        }
        stage('built stage') {
            steps{
                sh 'mvn package'     
            }    
        }
        stage('deploy-tomcat') {
            steps{
                sh 'cp /root/.jenkins/workspace/tomact-project-pipeline/target/petclinic.war /opt/apache-tomcat-9.0.65/webapps/'
            }
        }
   } 
}   
    
