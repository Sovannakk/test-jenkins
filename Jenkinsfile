// pipeline {
//     agent any

//     triggers {
//         pollSCM('* * * * *')
//     }

//     stages {
//         stage('Checkout') {
//             steps {
//                 checkout scm
//                 echo 'Source code checked out successfully'
//             }
//         }

//         stage('Build') {
//             steps {
//                 sh 'chmod +x app.sh'
//                 sh './app.sh'
//             }
//         }
//     }
// }

pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x app.sh'
                sh './app.sh'
            }
        }
    }
}