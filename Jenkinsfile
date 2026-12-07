/* groovylint-disable CompileStatic, NestedBlockDepth, GStringExpressionWithinString */
pipeline {
    agent { label 'agent' }
    options {
        skipDefaultCheckout()
    }
    environment {
        // Set the default value for the environment variable
        PUBLISH_TOKEN = credentials('AzureDevOpsPluginPublishToken')
    }

    stages {
        stage('Checkout') {
            steps {
                sh 'docker run --rm -v "$WORKSPACE":/work node:18 find /work -mindepth 1 -delete'
                checkout scm
            }
        }
        stage('Publish Plugin') {
            steps {
                sh '''
                    chmod u+x pipeline.sh
                    ./pipeline.sh
                '''
            }
        }
    }

    post {
        always {
            sh 'docker run --rm -v "$WORKSPACE":/work node:18 find /work -mindepth 1 -delete'
        }
    }

    // post {
    //     always {
    //         notifySlack(currentBuild.currentResult, currentBuild.durationString)
    //     }
    // }
}
