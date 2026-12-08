pipeline {
    agent any

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'stg', 'prod'],
            description: 'Select the environment'
        )
    }

    stages {
        stage('init') {
            steps {
                terraform init
            }
        }

        stage('select workspace') {
            steps {
               terraform workspace select ${params.ENVIRONMENT} 
            }
        }
       stage('plan') {
            steps {
               terraform plan --var-file ${params.ENVIRONMENT}.tfvars 
            }
        }
       stage('apply') {
            steps {
               terraform apply --var-file ${params.ENVIRONMENT}.tfvars --auto-approve
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
