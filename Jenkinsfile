pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
        stage('Human Intervention') {
            input {
                message "Does the staging site look okay?"
                ok "Yes, proceed to Prod"
                submitter "ops-team"
                parameters {
                    string(name: 'RELEASE_NOTES', defaultValue: '', description: 'Final notes')
                }
            }
            steps {
                echo "Deploying with notes: ${RELEASE_NOTES}"
            }
        }
    }
}