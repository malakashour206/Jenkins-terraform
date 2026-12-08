pipeline {
    agent any
pipeline {
    agent any

    environment {
        AWS_ACCESS_KEY_ID = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')
        AWS_DEFAULT_REGION = 'eu-north-1'
    }

    
}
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
