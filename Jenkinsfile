pipeline{
    agent any
    stages{
        stage('Hello Stage'){
            steps{
                sh 'echo "running inside branch ${env.BRANCH_NAME}"'
            }
        }
    }
}