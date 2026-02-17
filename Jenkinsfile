pipeline {
  agent any
  stages {
    stage('Fetch Code') {
      steps {
        git(url: 'https://github.com/devopspractice87-ui/my-practice-repo.git', branch: 'Main')
        tool(name: 'nodejs', type: 'node')
      }
    }

    stage('Install De[') {
      steps {
        sh 'npn install'
      }
    }

    stage('Run App') {
      steps {
        sh 'npn start'
      }
    }

  }
}