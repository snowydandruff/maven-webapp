pipeline {

    agent any

    stages {

        stage('Check Maven Version') {
            steps {
                sh 'mvn -version'
            }
        }

        stage('Clean Project') {
            steps {
                sh 'mvn clean'
            }
        }

        stage('Build WAR File') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy using Ansible') {
            steps {
                sh 'sudo ansible-playbook -i ansible/hosts ansible/deploy.yml'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -s http://localhost:9090/maven-webapp/ | head'
            }
        }

        stage('Deployment Success') {
            steps {
                echo 'Web Application deployed successfully!'
            }
        }
    }
}
