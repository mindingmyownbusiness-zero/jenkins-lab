pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: python
      image: python:3.12-slim
      command:
        - cat
      tty: true
'''
        }
    }

    stages {
        stage('Check Python') {
            steps {
                container('python') {
                    sh 'python3 --version'
                }
            }
        }

        stage('Test') {
            steps {
                container('python') {
                    sh 'python3 -m pip install --no-cache-dir unittest-xml-reporting'
                    sh 'mkdir -p test-reports'
                    sh 'python3 -m xmlrunner discover -v -o test-reports'
                }
            }
        }
    }

    post {
        always {
            junit 'test-reports/*.xml'

            archiveArtifacts artifacts: 'test-reports/*.xml',
                            fingerprint: true
        }
    }
}