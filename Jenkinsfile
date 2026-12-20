groovy
pipleline {
  agent any 

  stages {
    stage('compile') {
      steps {
        echo 'Compiling...'
        sh 'javac HelloWorld.java'
      }
    }
    stages('Run') {
      steps {
        echo 'Running...'
        sh 'java HelloWorld'
      }
    }
  }
}
