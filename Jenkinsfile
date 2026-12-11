
pipeline {
agent any 
stages {
   stage("Hello") {
         steps {
               echo 'Hello from Jenkins'
            }
}
   stage("Look around") {

             steps {
                      sh 'python3 --version'
                      sh 'pwd'
                      sh 'ls -la'
               }
}

}
}
