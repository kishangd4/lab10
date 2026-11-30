pipeline{
  agent any

  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }

    stage('Build'){
      steps{
        echo 'Compiling Java application'
        bat 'javac App.java AppTest.java'
      }
    }

    stage('Test'){
      steps{
        echo 'Executing automates tests'
        bat 'java -cp . AppTest'
      }
    }

    stage('Run Application'){
      steps{
        echo 'Running Java application'
        bat 'java -cp . AppTest'
      }
    }
  }

  post{
    success{
      echo 'CI pipeline completed successfully'
    }
    failure{
      echo 'CI pipeline Failed'
    }
  }
}
