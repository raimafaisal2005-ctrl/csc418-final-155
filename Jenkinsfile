pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn package -DskipTests'
                archiveArtifacts artifacts: 'target/shopcalc.jar',
                                 fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t shopcalc-155:${BUILD_NUMBER} .'
            }
        }

        stage('Approval') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    input message: 'Approve ShopCalc deployment?',
                          ok: 'Deploy'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop shopcalc-155 || true
                    docker rm shopcalc-155 || true

                    docker run -d \
                      --name shopcalc-155 \
                      -p 8155:8080 \
                      -e REG_NO=FA23-BSE-155 \
                      shopcalc-155:${BUILD_NUMBER}
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    sleep 5

                    RESULT1=$(curl -fsS "http://localhost:8155/score?x=5")
                    RESULT2=$(curl -fsS "http://localhost:8155/score?x=10")

                    test "$RESULT1" = "32"
                    test "$RESULT2" = "52"

                    echo "Smoke tests passed!"
                '''
            }
        }
    }

    post {
        success {
            echo 'ShopCalc deployment successful!'
        }

        failure {
            echo 'ShopCalc pipeline failed!'
        }

        always {
            sh 'docker image prune -f || true'
        }
    }
}