pipeline {
    agent any

    options {
        timestamps()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {
        stage('Branch info') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                dir('maven') {
                    sh 'mvn -B clean compile'
                }
            }
        }

        stage('Test') {
            steps {
                dir('maven') {
                    sh 'mvn -B test'
                }
            }
            post {
                always {
                    junit 'maven/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                dir('maven') {
                    sh 'mvn -B package -DskipTests'
                    archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                }
            }
        }

        stage('Run') {
            when {
                branch 'main'
            }
            steps {
                dir('maven') {
                    sh 'java -jar target/calculator.jar'
                }
            }
        }
    }

    post {
        success { echo "Pipeline succeeded on ${env.BRANCH_NAME}." }
        failure { echo "Pipeline failed on ${env.BRANCH_NAME}." }
    }
}
