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
                sh """
                terraform init
                """
            }
        }

   stage('Select Workspace') {
    steps {
        sh """
            terraform workspace select ${params.ENVIRONMENT} || \
            terraform workspace new ${params.ENVIRONMENT}
        """
    }
}
      stage('Terraform Plan') {
    steps {
        sh """
            terraform plan \
            -var-file=${params.ENVIRONMENT}.tfvars
        """
    }
}
     stage('Terraform Apply') {
    steps {
        sh """
            terraform apply \
            -var-file=${params.ENVIRONMENT}.tfvars \
            --auto-approve
        """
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
