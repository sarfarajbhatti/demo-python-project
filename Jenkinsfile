pipeline {

    agent any

    stages {

        stage('Clone Repository') {

            steps {

                git branch: 'main',
                url: 'https://github.com/sarfarajbhatti/demo-python-project.git'
            }
        }

        stage('Check Python Version') {

            steps {

                sh 'python3 --version'
            }
        }

        stage('Create Virtual Environment') {

            steps {

                sh 'python3 -m venv venv'
            }
        }

        stage('Install Dependencies') {

            steps {

                sh '''
                . venv/bin/activate

                pip install --upgrade pip

                pip install -r requirements.txt
                '''
            }
        }

        stage('Run Test Cases') {

            steps {

                sh '''
                . venv/bin/activate

                pytest
                '''
            }
        }
    }

    post {

        success {

            emailext(
                subject: 'Jenkins Build SUCCESS ✅',

                body: '''
                Build Successful 🚀

                Your Jenkins Pipeline executed successfully.

                Project: demo-python-project

                All stages completed successfully.
                ''',

                to: 'bhattisarfarajkhan97@gmail.com'
            )
        }

        failure {

            emailext(
                subject: 'Jenkins Build FAILED ❌',

                body: '''
                Build Failed ❌

                Please check Jenkins Console Output.
                ''',

                to: 'bhattisarfarajkhan97@gmail.com'
            )
        }

        always {

            echo 'Pipeline Execution Completed 🚀'
        }
    }
}