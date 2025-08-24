pipeline {
  agent any
  environment {
    ANYPNT_CRED = credentials('deepak24796kumar') // Use your Jenkins credential ID here
  }
  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }
    stage('Build') {
      steps {
        bat 'mvn clean package'
      }
    }
    stage('Deploy to CloudHub') {
      steps {
        bat """
          mvn mule:deploy ^
            -Danypoint.platform.username=%ANYPNT_CRED_USR% ^
            -Danypoint.platform.password=%ANYPNT_CRED_PSW% ^
            -Danypoint.platform.environment=Dev
          """
      }
    }
  }
}
