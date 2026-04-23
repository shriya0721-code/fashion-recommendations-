// AI Study Coach — Jenkins Declarative Pipeline
// Stages: Build → Test → Deploy (sequential; halts on any failure)
// Requirements: 11.1–11.6

pipeline {
    agent any

    options {
        // Halt subsequent stages automatically on failure (declarative default)
        skipStagesAfterUnstable()
    }

    stages {

        // ── Stage 1: Build ────────────────────────────────────────────────────
        // Install npm dependencies and produce build artefacts for both apps.
        // Requirement 11.2
        stage('Build') {
            steps {
                echo 'Installing backend dependencies...'
                dir('backend') {
                    sh 'npm ci'
                }

                echo 'Installing frontend dependencies and building production assets...'
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build'
                }
            }
        }

        // ── Stage 2: Test ─────────────────────────────────────────────────────
        // Run Jest (backend) and Vitest (frontend); fail pipeline on any failure.
        // Requirement 11.3
        stage('Test') {
            steps {
                echo 'Running backend tests (Jest)...'
                dir('backend') {
                    sh 'npm test'
                }

                echo 'Running frontend tests (Vitest)...'
                dir('frontend') {
                    sh 'npm test'
                }
            }
        }

        // ── Stage 3: Deploy ───────────────────────────────────────────────────
        // Build Docker images via docker-compose, then start all services.
        // Requirement 11.4
        stage('Deploy') {
            steps {
                echo 'Building Docker images...'
                sh 'docker-compose build'

                echo 'Starting application services...'
                sh 'docker-compose up -d'
            }
        }
    }

    // ── Post-build actions ────────────────────────────────────────────────────
    // Report pipeline outcome regardless of result. Requirement 11.6
    post {
        success {
            echo 'Pipeline completed successfully — application is running.'
        }
        failure {
            echo 'Pipeline failed — check the stage logs above for details.'
        }
        unstable {
            echo 'Pipeline is unstable — review test results.'
        }
    }
}
