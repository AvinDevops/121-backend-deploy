pipeline {
    agent {
        label 'AGENT-1'
    }
    options {
        timeout(time: 30, unit: 'MINUTES')
        disableConcurrentBuilds()
        ansiColor('Xterm')
    }
    parameters {
        string(name: 'appVersion', defaultValue: '1.0.0', description: 'What is the application version?')
    }
    stages {
        // stage('test') {
        //     steps {
        //         script {
        //             echo "Application Version: ${params.appVersion}"
        //         }
        //     }
            
        // }   
        stage('Init') {
            steps {
                sh """
                    cd terraform
                    terraform init -var="app_version=${params.appVersion}"
                """
            }
        }
        stage('Plan') {
            steps {
                sh """
                    pwd
                    cd terraform
                    terraform plan -var="app_version=${params.appVersion}"
                """
            }
        }
        stage('Apply') {
            steps {
                sh """
                    cd terraform
                    terraform apply -auto-approve -var="app_version=${params.appVersion}"
                """
            }
        }
    }
    post {
        always {
            echo 'I will always run'
            deleteDir()
        }
        success {
            echo 'I will run, when it is success'
        }
        failure {
            echo 'I will run, when it is failed'
        }
    }
}