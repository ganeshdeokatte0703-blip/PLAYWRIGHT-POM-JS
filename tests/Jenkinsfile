pipeline {
    agent any

    // tools {
    //     nodejs 'NodeJS18'
    // }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ganeshdeokatte0703-blip/PLAYWRIGHT-POM-JS.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                bat 'npx playwright install'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                bat 'npx playwright test'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed'
        }
        success {
            echo '✅ Playwright JS tests passed'
        }
        failure {
            echo '❌ Playwright JS tests failed'
        }
    }
}
