pipeline {
    agent any
    environment {
        DOCKERHUB_USER = 'barabk'
        IMAGE          = '5erp-bi3_devops_project'
        FRONTEND_IMAGE = '5erp-bi3_devops_project_frontend'
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { dir('backend') { sh 'chmod +x mvnw && ./mvnw clean package -DskipTests' } }
        }
        stage('Test') {
            steps { dir('backend') { sh './mvnw test' } }
            post { always { junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml' } }
        }
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'TOKEN')]) {
                        sh './mvnw verify org.sonarsource.scanner.maven:sonar-maven-plugin:5.1.0.4751:sonar -Dsonar.projectKey=gestion-projets -Dsonar.projectName=gestion-projets -Dsonar.host.url=http://localhost:9000 -Dsonar.token=$TOKEN'
                    }
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t $DOCKERHUB_USER/$IMAGE:latest backend'
                sh 'docker build -t $DOCKERHUB_USER/$FRONTEND_IMAGE:latest frontend'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                 usernameVariable: 'U', passwordVariable: 'P')]) {
                    sh 'echo "$P" | docker login -u "$U" --password-stdin'
                    sh 'docker push $DOCKERHUB_USER/$IMAGE:latest'
                    sh 'docker push $DOCKERHUB_USER/$FRONTEND_IMAGE:latest'
                }
            }
        }
        stage('Deploy') {
            steps { sh 'docker compose up -d --build --force-recreate' }
        }
    }
}
