pipeline {
    agent any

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
    }
}