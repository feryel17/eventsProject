pipeline {
    agent any

    parameters {
        booleanParam(name: 'DEPLOY_AWS',
                     defaultValue: false,
                     description: 'Cocher pour lancer la partie AWS (Terraform + Kubernetes)')
        choice(name: 'TF_ACTION',
               choices: ['apply', 'destroy'],
               description: 'apply = creer et deployer sur AWS / destroy = tout supprimer sur AWS')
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
rm -f settings.xml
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
        stage('Publish Release to Nexus') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                                                  usernameVariable: 'NEXUS_USER',
                                                  passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
mvn org.codehaus.mojo:versions-maven-plugin:2.16.2:set -DnewVersion=1.0.0 -DgenerateBackupPoms=false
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
rm -f settings.xml
'''
                }
            }
        }

        stage('Test AWS Credentials') {
            when { expression { params.DEPLOY_AWS } }
            steps {
                runWithAwsCreds {
                    sh 'aws sts get-caller-identity'
                }
            }
        }

        stage('Setup Terraform') {
            when { expression { params.DEPLOY_AWS && params.TF_ACTION == 'apply' } }
            steps {
                runWithAwsCreds {
                    sh '''
mkdir -p /var/jenkins_home/terraform-state
cd terraform
terraform init -input=false
terraform apply -auto-approve -input=false -state=/var/jenkins_home/terraform-state/terraform.tfstate
'''
                }
            }
        }

        stage('Update Kubeconfig') {
            when { expression { params.DEPLOY_AWS && params.TF_ACTION == 'apply' } }
            steps {
                runWithAwsCreds {
                    sh '''
aws eks update-kubeconfig --name events-cluster --region us-east-1
kubectl get nodes
'''
                }
            }
        }

        stage('Deploy to AWS Kubernetes') {
            when { expression { params.DEPLOY_AWS && params.TF_ACTION == 'apply' } }
            steps {
                runWithAwsCreds {
                    sh '''
kubectl apply -f k8s/mysql.yaml
kubectl rollout status deployment/mysql --timeout=180s
sleep 30
kubectl apply -f k8s/app.yaml
kubectl rollout status deployment/eventsproject --timeout=300s
for i in $(seq 1 30); do
  HOST=$(kubectl get svc eventsproject-service -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
  [ -n "$HOST" ] && break
  sleep 10
done
kubectl get pods,svc,deploy
echo "URL : http://$HOST/events/event/getLogs/2020-01-01/2030-12-31"
'''
                }
            }
        }

        stage('Destroy AWS') {
            when { expression { params.DEPLOY_AWS && params.TF_ACTION == 'destroy' } }
            steps {
                runWithAwsCreds {
                    sh '''
aws eks update-kubeconfig --name events-cluster --region us-east-1 || true
kubectl delete -f k8s/app.yaml --ignore-not-found --timeout=180s || true
kubectl delete -f k8s/mysql.yaml --ignore-not-found --timeout=120s || true
sleep 30
cd terraform
terraform init -input=false
terraform destroy -auto-approve -input=false -state=/var/jenkins_home/terraform-state/terraform.tfstate
'''
                }
            }
        }
    }
    post {
        success {
            mail to: 'bellazregferyel@gmail.com',
                 subject: "SUCCESS : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le build a reussi.\nDetails : ${env.BUILD_URL}"
        }
        failure {
            mail to: 'bellazregferyel@gmail.com',
                 subject: "ECHEC : ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                 body: "Le build a echoue.\nDetails : ${env.BUILD_URL}console"
        }
    }
}

def runWithAwsCreds(Closure body) {
    withCredentials([
        string(credentialsId: 'aws-access-key',    variable: 'AWS_ACCESS_KEY_ID'),
        string(credentialsId: 'aws-secret-key',    variable: 'AWS_SECRET_ACCESS_KEY'),
        string(credentialsId: 'aws-session-token', variable: 'AWS_SESSION_TOKEN')
    ]) {
        withEnv(['AWS_DEFAULT_REGION=us-east-1', "KUBECONFIG=${env.WORKSPACE}/kubeconfig"]) {
            body()
        }
    }
}