pipeline{
	agent any
	stages{
		stage("Fetch code"){
			steps{
				git branch: 'main',url:'https://github.com/Firstname-lastname1054/webapp.git'
			}
		}
                stage("Build Docker Image"){
                        steps{
				sh 'docker build -t firstnamelastname4435/webapp:${BUILD_NUMBER} .'
                        }
                }
                stage("Login to Docker Hub"){
                        steps{
				script {
					withCredentials([usernamePassword(credentialsId: 'docker_4435', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
					sh "echo ${DOCKER_PASSWORD} | docker login -u ${DOCKER_USERNAME} --password-stdin "
					}
				} 
                        }
                }
                stage("Push Image to Docker"){
                        steps{
				sh 'docker push firstnamelastname4435/webapp:${BUILD_NUMBER}'
                        }	
                }
		stage("Update image to minikube"){
                        steps{
                                sh 'kubectl set image deployment dep1 nginx=firstnamelastname4435/webapp:${BUILD_NUMBER}'
                        }
                }

	}
}
