  pipeline {
      agent any
        tools{
        maven 'Maven'
        }
        
       stages{
          stage('checkout'){
          steps{
             git branch:'master',url:'https://github.com/bitcsedevops11/Mavenapp.git'
             }
            }
            
          stage('Build'){
          steps{
           sh 'mvn clean package'
           }
          }
          
          stage('Test'){
          steps{
          sh 'mvn test'
          }
          }
          
          stage('Run Application'){
          steps{
          sh 'java -jar target/Mavenapp-1.0-SNAPSHOT.jar'
          }
          }
          
          }
          
          post{
            success{
            echo'build success'
            }
            
            failure{
            echo 'build failes'
            }
            
          }
         }       
