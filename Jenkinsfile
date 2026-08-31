pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('System Information') {
            steps {
                echo '========== SYSTEM INFORMATION =========='
                bat '''
                    echo.
                    echo ===== Operating System Info =====
                    systeminfo
                    echo.
                    echo ===== Current User =====
                    whoami
                    echo.
                    echo ===== Current Directory =====
                    cd
                    echo.
                    echo ===== Environment Variables =====
                    set
                    echo.
                    echo ===== Disk Space =====
                    wmic logicaldisk get name,size,freespace
                    echo.
                    echo ===== Java Version =====
                    java -version
                '''
            }
        }

        stage('Jenkins Environment') {
            steps {
                echo '========== JENKINS ENVIRONMENT =========='
                bat '''
                    echo.
                    echo ===== Jenkins Home =====
                    echo %JENKINS_HOME%
                    echo.
                    echo ===== Jenkins URL =====
                    echo %JENKINS_URL%
                    echo.
                    echo ===== Build Number =====
                    echo %BUILD_NUMBER%
                    echo.
                    echo ===== Build Tag =====
                    echo %BUILD_TAG%
                    echo.
                    echo ===== Build ID =====
                    echo %BUILD_ID%
                    echo.
                    echo ===== Workspace =====
                    echo %WORKSPACE%
                    echo.
                    echo ===== Node Name =====
                    echo %NODE_NAME%
                    echo.
                    echo ===== Job Name =====
                    echo %JOB_NAME%
                '''
            }
        }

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
            echo '========== BUILD SUMMARY =========='
            bat '''
                echo Build Status: %BUILD_RESULT%
                echo Build Number: %BUILD_NUMBER%
                echo Build Duration: Will be shown in Jenkins UI
            '''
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
