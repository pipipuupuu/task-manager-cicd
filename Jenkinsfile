pipeline {
    /*
     * Конвейер выполняется на Windows Agent с меткой windows-java21-agent.
     * Если такого агента нет, замените блок agent на: agent any
     */
    agent any
    environment {
        PATH = "C:\\Program Files\\apache-maven-3.9.16\\bin;${env.PATH}"
    }
    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    // Опрос репозитория каждые 2 минуты (способ запуска SCM Polling).
    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Получение исходного кода из Git'
                checkout scm
            }
        }

        stage('Toolchain') {
            steps {
                echo 'Проверка Java, Maven и Git'
                bat 'java -version'
                bat 'mvn -version'
                bat 'git --version'
            }
        }

        /*
         * Индивидуальное задание, вариант 8:
         * статический анализ кода (Checkstyle) до сборки и тестов.
         * При нарушении правил Maven завершается ошибкой, конвейер останавливается.
         */
        stage('Static Analysis') {
            steps {
                echo 'Статический анализ исходного кода (Checkstyle)'
                bat 'mvn -B -ntp checkstyle:check'
            }
        }

        stage('Build and Verify') {
            steps {
                echo 'Запуск полной проверки проекта (модульные и интеграционные тесты)'
                bat 'mvn -B -ntp clean verify'
            }
        }

        stage('Generate Reports') {
            steps {
                echo 'Формирование HTML-отчёта Surefire'
                bat 'mvn -B -ntp surefire-report:report-only'
                echo 'Формирование HTML-отчёта JaCoCo'
                bat 'mvn -B -ntp jacoco:report'
            }
        }
    }

    post {
        always {
            junit(
                allowEmptyResults: true,
                testResults: 'target/surefire-reports/TEST-*.xml,target/failsafe-reports/TEST-*.xml'
            )
            archiveArtifacts(
                artifacts: 'target/surefire-reports/**,target/failsafe-reports/**,target/site/**,target/checkstyle-result.xml',
                allowEmptyArchive: true
            )
        }
        success {
            archiveArtifacts(
                artifacts: 'target/task-manager-cicd-1.0.0.jar',
                fingerprint: true
            )
        }
        failure {
            echo 'Pipeline завершился с ошибкой. Изучите Console Output и отчёты.'
        }
        unstable {
            echo 'Pipeline имеет статус UNSTABLE. Проверьте результаты тестирования.'
        }
    }
}
