```groovy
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
                <h2>Build Successful 🚀</h2>

                <p>Your Jenkins Pipeline executed successfully.</p>

                <p><b>Project:</b> demo-python-project</p>

                <p>All stages completed successfully ✅</p>
                ''',
                to: 'bhattisarfarajkhan97@gmail.com'
            )
        }

        failure {

            emailext(
                subject: 'Jenkins Build FAILED ❌',
                body: '''
                <h2>Build Failed ❌</h2>

                <p>Your Jenkins Pipeline execution failed.</p>

                <p>Please check Jenkins Console Output.</p>
                ''',
                to: 'bhattisarfarajkhan97@gmail.com'
            )
        }

        always {

            echo 'Pipeline Execution Completed 🚀'
        }
    }
}
```
