pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[url: scm.userRemoteConfigs[0].url]]
                ])
            }
        }

        stage('Setup') {
            steps {
                echo 'Setting up Python environment...'
                bat '''
                    "C:\\Users\\pavan\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" --version
                    "C:\\Users\\pavan\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" -m pip install --upgrade pip
                '''
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running application...'
                bat '''
                    "C:\\Users\\pavan\\AppData\\Local\\Programs\\Python\\Python314\\python.exe" tm1.py
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: '**/*.py', allowEmptyArchive: true
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
            cleanWs()
        }
        success {
            echo 'Build successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
