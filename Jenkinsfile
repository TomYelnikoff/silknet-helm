// CI/CD pipeline: Jenkins validates and verifies, ArgoCD deploys (GitOps).
//
//   any branch : Lint -> Render + schema check -> Package        (CI)
//   main only  : -> ArgoCD refresh/sync/wait -> revision check -> smoke test   (CD verification)
//
// ArgoCD owns deployment: it watches `main` and applies the chart to the cluster.
// Jenkins never touches the cluster directly; it only talks to the ArgoCD API
// using a least-privilege token (read + sync on the silknet-helm app only).
pipeline {
  agent any

  options {
    timestamps()
    timeout(time: 20, unit: 'MINUTES')
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    // Jenkins -> ArgoCD (both run inside the same cluster)
    ARGOCD_SERVER     = 'argocd-server.argocd.svc.cluster.local'
    ARGOCD_OPTS       = '--insecure --grpc-web'
    ARGOCD_AUTH_TOKEN = credentials('argocd-token')   // Jenkins "Secret text" credential
    APP               = 'silknet-helm'
    CHART             = 'web-chart'
    // In-cluster URL of the deployed demo app (used by the smoke test)
    APP_URL           = 'http://silknet-helm-web-chart.helm-demo.svc.cluster.local'
  }

  stages {
    stage('Tools') {
      steps {
        sh '''
          helm version --short
          argocd version --client --short
          kubeconform -v
          git --version
        '''
      }
    }

    stage('Lint') {
      steps {
        sh 'helm lint $CHART -f $CHART/values-dev.yaml'
        // prod requires the secret at deploy time, so pass a dummy value for linting only
        sh 'helm lint $CHART -f $CHART/values-prod.yaml --set secret.dbPassword=ci-lint-only'
      }
    }

    stage('Render & validate') {
      steps {
        sh '''
          helm template ci $CHART -f $CHART/values-dev.yaml  > rendered-dev.yaml
          helm template ci $CHART -f $CHART/values-prod.yaml --set secret.dbPassword=ci-lint-only > rendered-prod.yaml
          # Validate rendered manifests against the Kubernetes JSON schemas (CRD kinds without a schema are skipped)
          kubeconform -strict -summary -ignore-missing-schemas rendered-dev.yaml rendered-prod.yaml
        '''
        archiveArtifacts artifacts: 'rendered-*.yaml', fingerprint: true
      }
    }

    stage('Package') {
      steps {
        sh 'helm package $CHART --destination dist'
        archiveArtifacts artifacts: 'dist/*.tgz', fingerprint: true
      }
    }

    stage('Deploy via ArgoCD') {
      when { branch 'main' }
      steps {
        sh '''
          # Make ArgoCD fetch the new commit now instead of waiting for its poll interval
          argocd app get $APP --hard-refresh >/dev/null
          argocd app sync $APP --timeout 180 || true     # no-op if auto-sync already applied it
          argocd app wait $APP --sync --health --timeout 300
        '''
      }
    }

    stage('Verify revision') {
      when { branch 'main' }
      steps {
        sh '''
          DEPLOYED=$(argocd app get $APP -o json | jq -r '.status.sync.revision')
          echo "git commit : $GIT_COMMIT"
          echo "deployed   : $DEPLOYED"
          [ "$DEPLOYED" = "$GIT_COMMIT" ] || { echo "ArgoCD is not running this commit"; exit 1; }
          argocd app get $APP -o json | jq -e '.status.health.status == "Healthy" and .status.sync.status == "Synced"' >/dev/null
          echo "ArgoCD app $APP is Synced and Healthy at $DEPLOYED"
        '''
      }
    }

    stage('Smoke test') {
      when { branch 'main' }
      steps {
        sh '''
          EXPECTED=$(sed -n 's/^ *message: *"\\(.*\\)"/\\1/p' $CHART/values-dev.yaml)
          echo "expecting page to contain: $EXPECTED"
          for i in $(seq 1 12); do
            if curl -fsS --max-time 5 "$APP_URL" | grep -qF "$EXPECTED"; then
              echo "smoke test passed"; exit 0
            fi
            echo "attempt $i failed, retrying..."; sleep 5
          done
          echo "smoke test failed"; exit 1
        '''
      }
    }
  }

  post {
    success { echo "Pipeline OK (${env.BRANCH_NAME} @ ${env.GIT_COMMIT?.take(7)})" }
    failure { echo "Pipeline FAILED (${env.BRANCH_NAME})" }
    cleanup { cleanWs() }
  }
}
