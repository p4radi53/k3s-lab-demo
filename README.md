# k3s-lab-demo

Demo FastAPI app for [k3s-lab](https://github.com/p4radi53/k3s-lab), served at
https://demo.lab.p4radi53.com.

- `app/`: the app. On `main`, `.github/workflows/app.yml` builds `ghcr.io/p4radi53/k3s-lab-demo:sha-<7>`
  and the `k3s-lab-bot` app commits the new tag to `kubernetes/deployment.yaml`.
- `kubernetes/`: the manifests. k3s-lab's Argo CD `demo` app deploys them into the `demo`
  namespace; its AppProject allows nothing else.
- `.github/rulesets/`: the `main` ruleset; only `k3s-lab-bot` bypasses it. Apply with
  `.github/rulesets/apply.sh`.
