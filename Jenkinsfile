pipeline {
    // executer le pipeline sur le seul noeud disponible : le conteneur Jenkins
    agent any

    options {
        timestamps()              // heure devant chaque ligne du journal
        disableConcurrentBuilds() // jamais deux builds en meme temps sur une branche
    }

    environment {
        IMAGE = 'beestore'
        TAG = "${BUILD_NUMBER}"   // numero du build fourni par Jenkins : 1, 2, 3...
    }

    stages {
        stage('Build') {
            steps { sh 'mvn -B clean compile' }
        }

        stage('Test') {
            steps { sh 'mvn -B verify' } // tests + rapport JaCoCo
            post {
                // publier les resultats meme si un test echoue
                always { junit 'target/surefire-reports/*.xml' }
            }
        }

        stage('SonarCloud') {
            // lit l'identifiant SONAR_TOKEN (Secret text) dans le coffre de Jenkins
            environment { SONAR_TOKEN = credentials('SONAR_TOKEN') }
            steps {
                sh '''mvn -B sonar:sonar \
                    -Dsonar.host.url=https://sonarcloud.io \
                    -Dsonar.organization=ghaida-rais \
                    -Dsonar.projectKey=ghaida-rais_demo-devops'''
            }
        }

        stage('Docker Build') {
            steps { sh 'docker build -f Dockerfile.multistage -t $IMAGE:$TAG .' }
        }

        stage('Docker Push') {
            when { branch 'master' } // saute sur les branches de TP
            steps {
                // lit dockerhub-credentials (Username with password) dans le coffre
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DH_USER', passwordVariable: 'DH_TOKEN')]) {
                    sh '''echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin
docker tag $IMAGE:$TAG $DH_USER/$IMAGE:jenkins-$TAG
docker push $DH_USER/$IMAGE:jenkins-$TAG || docker push $DH_USER/$IMAGE:jenkins-$TAG || docker push $DH_USER/$IMAGE:jenkins-$TAG
docker logout'''
                }
            }
        }
    }

    post {
        success { echo 'Pipeline termine avec succes' }
        failure { echo 'Pipeline en echec : ouvrez le journal de l etape en rouge' }
    }
}
