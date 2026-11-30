pipeline {
  agent any
  stages{
    stage('Checkout'){
      steps {
        checkout scm
      }
    }
    stage('Build'){
      steps {
        echo 'Compiling Java application'
        bat 'javac AppTest.java'
      }
    }
    stage('Test'){
      steps {
        echo 'Executing automated tests'
        bat 'java -cp . AppTest'
      }
    }
    stage('Run Application'){
      steps {
        echo 'Running Java application'
        bat 'java -cp . AppTest'
      }
    }
  }
  post{
    success{
      echo 'CI Pipeline completed sucessfully'
    }
    failure{
      echo 'CI Pipeline failed'
    }
  }
}
