node {
    stage('Inspect Workspace') {
        // Displays files in the workspace directory to debug
        bat 'dir'
    }

    stage('Build') {
        echo 'Installing dependencies and building React app...'
        script {
            if (fileExists('package.json')) {
                bat 'npm install'
                bat 'npm run build'
            } else if (fileExists('my-react-app/package.json')) {
                dir('my-react-app') {
                    bat 'npm install'
                    bat 'npm run build'
                }
            } else {
                error 'package.json was not found in the root directory or my-react-app subfolder.'
            }
        }
    }

    stage('Test') {
        echo 'Running tests...'
        script {
            if (fileExists('package.json')) {
                bat 'npm test -- --watchAll=false'
            } else if (fileExists('my-react-app/package.json')) {
                dir('my-react-app') {
                    bat 'npm test -- --watchAll=false'
                }
            }
        }
    }

    stage('Deploy') {
        echo 'Deploying application...'
        echo 'App built successfully and ready for deployment!'
    }
}