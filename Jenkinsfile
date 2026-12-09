pipeline {
    agent any

    stages {
        stage('Install Dependencies') {
            steps {
                sh './mvnw -B -ntp dependency:go-offline'
            }
        }
        stage('Build App') {
            steps {
                sh './mvnw -B -ntp package -DskipTests'
            }
        }
        stage('Run Tests') {
            steps {
                sh './mvnw -B -ntp test'
            }
        }
        stage('Stop Previous Version') {
            steps {
                sh 'pkill -f "simplecrud-0.0.1-SNAPSHOT.jar" || true'
                sh 'while pgrep -f "simplecrud-0.0.1-SNAPSHOT.jar"; do sleep 1; done'
            }
        }
        stage('Deploy App') {
            steps {
                sh 'JENKINS_NODE_COOKIE=dontKillMe nohup java -jar target/simplecrud-0.0.1-SNAPSHOT.jar --server.port=8081 --spring.datasource.url=jdbc:h2:file:~/productsDB > app.log 2>&1 &'
            }
        }
        stage('Health Check') {
            steps {
                sh 'curl -f --retry 10 --retry-delay 3 --retry-connrefused http://localhost:8081/actuator/health'
            }
        }
    }
}
