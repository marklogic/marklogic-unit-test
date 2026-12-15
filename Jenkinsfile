@Library('shared-libraries') _

def publishGradleHome = null

def setupDockerMarkLogic(String image){
  cleanupDocker()
  sh label:'mlsetup', script: '''#!/bin/bash
  echo "Removing any running MarkLogic server and clean up MarkLogic data directory"
    sudo /usr/local/sbin/mladmin remove
    sudo /usr/local/sbin/mladmin cleandata
    cd marklogic-unit-test
    docker compose down -v || true
    docker volume prune -f
    echo "Using image: "'''+image+'''
    docker pull '''+image+'''
    MARKLOGIC_IMAGE='''+image+''' MARKLOGIC_LOGS_VOLUME=marklogicLogs docker compose up -d --build
  '''
}

pipeline{
  agent {label 'devExpLinuxPool'}
  options {
    checkoutToSubdirectory 'marklogic-unit-test'
    buildDiscarder logRotator(artifactDaysToKeepStr: '7', artifactNumToKeepStr: '', daysToKeepStr: '30', numToKeepStr: '')
  }
  environment{
    JAVA_HOME_DIR="/home/builder/java/jdk-17.0.2"
    GRADLE_DIR   =".gradle"
    DMC_USER     = credentials('MLBUILD_USER')
    DMC_PASSWORD = credentials('MLBUILD_PASSWORD')
  }
  stages {
    stage('tests') {
      steps {
        setupDockerMarkLogic("ml-docker-db-dev-tierpoint.bed-artifactory.bedford.progress.com/marklogic/marklogic-server-ubi:latest-12")

        sh label: 'deploy-test-app', script: '''#!/bin/bash
          export JAVA_HOME=$JAVA_HOME_DIR
          export GRADLE_USER_HOME=$WORKSPACE/$GRADLE_DIR
          export PATH=$JAVA_HOME/bin:$PATH
          echo "JAVA_HOME is $JAVA_HOME"
          cd marklogic-unit-test
          ./gradlew -i mlWaitTillReady
          ./gradlew mlTestConnections
          ./gradlew mlDeploy
        '''

        sh label:'test', script: '''#!/bin/bash
          export JAVA_HOME=$JAVA_HOME_DIR
          export GRADLE_USER_HOME=$WORKSPACE/$GRADLE_DIR
          export PATH=$JAVA_HOME/bin:$PATH
          cd marklogic-unit-test
          echo "mlPassword=admin" > marklogic-junit5/gradle-local.properties
          ./gradlew test || true
        '''
        junit '**/build/**/*.xml'
      }
    }
    stage('publish'){
      when {
        branch 'develop'
      }
      steps{
        script {
          publishGradleHome = sh(
            script: 'mktemp -d "$WORKSPACE/gradle-publish-XXXXXXXXXX"',
            returnStdout: true
          ).trim()
          withEnv(["GRADLE_USER_HOME=${publishGradleHome}"]) {
            withCredentials([usernamePassword(
              credentialsId: 'ml-maven-artifactory-publish',
              usernameVariable: 'ORG_GRADLE_PROJECT_mavenUser',
              passwordVariable: 'ORG_GRADLE_PROJECT_mavenPassword'
            )]) {
              sh label:'publish', script: '''#!/bin/bash
                set -e
                set +x
                : "${ORG_GRADLE_PROJECT_publishUrl:?Global publish URL is missing}"
                : "${ORG_GRADLE_PROJECT_mavenUser:?Maven username is missing}"
                : "${ORG_GRADLE_PROJECT_mavenPassword:?Maven password is missing}"

                export JAVA_HOME=$JAVA_HOME_DIR
                export PATH=$JAVA_HOME/bin:$PATH
                cd marklogic-unit-test
                ./gradlew publish
              '''
            }
          }
        }
      }
      post {
        always {
          script {
            if (publishGradleHome) {
              withEnv(["PUBLISH_GRADLE_HOME=${publishGradleHome}"]) {
                sh '''#!/bin/bash
                  set -e
                  rm -rf -- "$PUBLISH_GRADLE_HOME"
                  test ! -e "$PUBLISH_GRADLE_HOME"
                  echo "Temporary Gradle home removed"
                '''
              }
            }
          }
        }
      }
    }
  }
}
