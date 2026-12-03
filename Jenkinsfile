pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Verificando sintaxis del codigo fuente Python...'
                sh 'python3 -m py_compile app.py'
            }
        }
        stage('Test') {
            steps {
                echo 'Ejecutando pruebas unitarias basicas...'
                sh 'python3 -c "import app; assert app.app is not None; print(\'OK\')"'
            }
        }
        stage('Analyze') {
            steps {
                echo 'Ejecutando analisis estatico SAST con SonarQube...'
                script {
                    def scannerHome = tool 'SonarScanner'
                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                echo 'Desplegando aplicacion Flask en entorno de prueba...'
                sh '''
                    docker rm -f flask-app || true
                    docker run -d --name flask-app --network devsecops-net -p 5000:5000 --volumes-from jenkins-devsecops -w "$WORKSPACE" python:3.10-slim bash -c "pip install -r requirements.txt && python app.py"
                    sleep 12
                '''
            }
        }
        stage('Security Test') {
            steps {
                echo 'Ejecutando OWASP Dependency-Check y OWASP ZAP...'
                dependencyCheck additionalArguments: '--scan ./ --format HTML --format XML', odcInstallation: 'DP-Check'
                sh '''
                    chmod 777 "$WORKSPACE"
                    docker run --rm --network devsecops-net --volumes-from jenkins-devsecops -w "$WORKSPACE" ghcr.io/zaproxy/zaproxy:stable zap-baseline.py -t "http://flask-app:5000/hello?name=TEST" -r zap-report.html || true
                '''
            }
        }
    }
    post {
        always {
            archiveArtifacts artifacts: 'dependency-check-report.*, zap-report.html', allowEmptyArchive: true
        }
    }
}
