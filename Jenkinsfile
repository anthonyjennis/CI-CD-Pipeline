node {
    stage('Checkout') {
        // Downloads the latest repository code into the Jenkins workspace
        checkout scm
    }
    stage('Build') {
        echo 'Installing dependencies and building React app...'
        bat 'npm install'
        bat 'npm run build'
    }
    stage('Test') {
        echo 'Running tests...'
        bat 'npm test -- --watchAll=false'
    }
    stage('Deploy') {
        echo 'Deploying application...'
        echo 'App built successfully and ready for deployment!'
    }
}