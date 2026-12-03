pipeline {
    agent any
    parameters {
        booleanParam(name: 'DEPLOY_AWS',
                     defaultValue: false,
                     description: 'Cocher pour déployer sur AWS (Terraform + Kubernetes)')
    }

    tools {
        maven 'M2_HOME'
    }

    stages {
        stage('Checkout GIT') {
            steps {
                git branch: 'develop',
                    url: 'https://github.com/feryel17/eventsProject.git'
            }
        }

        stage('MVN Clean') {
            steps { sh 'mvn clean' }
        }

        stage('Artifact Construction') {
            steps { sh 'mvn package -DskipTests' }
        }

        stage('Unit Tests') {
            steps { sh 'mvn test' }
            post {
                always { junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' }
            }
        }

        stage('MVN SonarQube') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.9.1.2184:sonar -Dsonar.projectKey=eventsProject -Dsonar.projectName=eventsProject'
                }
            }
        }
        stage('Publish to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                                                  usernameVariable: 'NEXUS_USER',
                                                  passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
cat > settings.xml <<EOF
<settings>
  <servers>
    <server>
      <id>nexus</id>
      <username>${NEXUS_USER}</username>
      <password>${NEXUS_PASS}</password>
    </server>
  </servers>
</settings>
EOF
mvn deploy -DskipTests -s settings.xml
'''
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t feryel177/eventsproject:1.0.0 .'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DH_USER',
                                                  passwordVariable: 'DH_PASS')]) {
                    sh '''
echo $DH_PASS | docker login -u $DH_USER --password-stdin
docker push feryel177/eventsproject:1.0.0
'''
                }
            }
        }
        stage('Test AWS Credentials') {
            when { expression { params.DEPLOY_AWS } }
            steps {
                echo 'Ici : vérification des credentials AWS'
            }
        }
    }
}