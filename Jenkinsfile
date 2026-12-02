@Library('jenkins-my-shared-libraries') _
pipeline{
    agent { label "dev" }
    stages{
        stage("Code Clone"){
            steps{
                script{
                clone("https://github.com/mohammedarbaz5/two-tier-flask-app.git","master")
            }
            }
        }
        stage("Trivy File System Scan"){
            steps{
                script{
                trivy()
                }
            }
        }
        stage("Build"){
            steps{
                echo "Yeh hai Arbaz on Jenkins"
                sh "docker build -t two-tier-flask-app ."
            }
        }
        stage("Test"){
            steps{
                echo "Developer / Tester tests bhi likh ke dega"
            }
        }
        stage("Push to Docker Hub"){
            steps{
                script{
                docker_push("dockerHubCredentials","two-tier-flask-app")
                }
            }
            }
        }
        stage("Deploy"){
            steps{
                echo "Docker compose se deploy hogya"
                sh '''
                    docker rm -f mysql flask-app || true
                    docker volume rm demo-cicd_mysql-data || true
                    docker compose up -d --build flask-app
                    docker update --memory 400m --memory-swap 800m mysql || true
                '''
            }
        }
    }
post{
     success{
         script{
         email_send_success("160923737011@lords.ac.in","160923737011@lords.ac.in")
     }
     }
    failure{
        script{
         email_send_failure("160923737011@lords.ac.in","160923737011@lords.ac.in")
     }
    }
}
