pipeline {
    agent any

    tools {
        maven 'Maven-EMS'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                dir('employee-management-system') {
                    sh 'mvn clean package'
                }
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'employee-management-system/target/*.jar'
            }
        }
        stage('SSH Deployment Test') {
            steps {
                sh '''
                    ssh -o BatchMode=yes jenkins-deploy@172.31.39.115 '/home/jenkins-deploy/ems-deploy/deploy.sh'
                '''
            }
        }
    }
}
