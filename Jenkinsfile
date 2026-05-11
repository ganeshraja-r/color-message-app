pipeline {
    agent any

    stages {

        stage('Show Branch Name') {
            steps {
                echo "Current Branch: ${env.BRANCH_NAME}"
            }
        }

        stage('Read Message File') {
            steps {
                script {
                    def text = readFile('message.txt')
                    echo text
                }
            }
        }
    }
}