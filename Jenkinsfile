pipeline {
    agent { label 'linux-python' }
    
    stages {
        stage('Проверить сумму заказа') {
            steps {
                sh 'rm -f report.xml'
                sh 'python3 -m pytest -q src/main/api/tests/test_checkout.py --junitxml=report.xml'
            }
        }
    }
    post {
        always {
            junit 'report.xml'
        }
    }
}
