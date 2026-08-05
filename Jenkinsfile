node {
    stage('Build') {
        echo 'Installing dependencies and building React app...'
        // Use 'bat' if Jenkins runs natively on Windows, or 'sh' if on Linux/Docker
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