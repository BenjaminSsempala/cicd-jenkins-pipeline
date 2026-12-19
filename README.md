# CI/CD Pipeline with Jenkins

A Jenkins pipeline that builds, tests, scans, containerizes and deploys a small Node.js/Express service to AWS EC2, with Terraform creating the deploy server.

**Stack:** Jenkins · Docker · Trivy · Docker Hub · Terraform · AWS EC2 · Node.js 22 / Express · Jest

```
Jenkins (local)  ──git clone──►  GitHub
   │ build · test · scan
   ├──docker push──►  Docker Hub  (cicd-node-app:<build number>, latest)
   └──ssh deploy───►  EC2 t2.micro (Amazon Linux 2)  ◄── http :80 ── browser
```

## Highlights
- **All stages passed on a real deployment:** build #2 went through Checkout, Install/Build, Test, Docker Build, Push, Deploy and Smoke Test, and the app answered on the EC2 host with `version` 2 ([screenshots](screenshots/README.md)).
- **Vulnerability gate:** Trivy fails the build on HIGH or CRITICAL findings that have a fix, so the image is never pushed. The runtime image drops npm, corepack and yarn because they carry their own CVEs.
- **Rollback on a failed deploy:** the previous container is kept until the smoke test on `/health` passes, and is restored if the new one fails to start or fails the check.
- **Traceable releases:** images are tagged with the Jenkins build number, the app reports it as `version`, and any earlier tag can be redeployed ([rollback steps](RUNBOOK.md#5-rollback)).
- **Secrets stay out of the repo:** credentials are Jenkins credential IDs used only inside `withCredentials` and `sshagent`, the registry token goes through `--password-stdin`, and EC2 requires IMDSv2 with an encrypted root disk.

## How it works
1. Jenkins checks out the repo and runs `npm ci` and `npm test` in a throwaway `node:22-alpine` container, so Node isn't needed on the Jenkins machine.
2. It builds the Docker image and scans it with Trivy.
3. It pushes the image to Docker Hub with the build number and `latest` tags.
4. It connects to the EC2 host over SSH, pulls the new tag and replaces the running container, publishing port 80 to the app's port 3000.
5. It calls `/health` from Jenkins, rolls back on failure, and always logs out of Docker Hub, removes local images and cleans the workspace.

The app has three routes:

| Route | Response |
|---|---|
| `GET /` | Greeting and app version |
| `GET /health` | `{"status": "ok"}` |
| `GET /add/:a/:b` | Sum of two integers (400 if either isn't an integer) |

## Run it

Locally:

```bash
npm install
npm test
npm start                 # http://localhost:3000
```

With Docker:

```bash
docker build -t cicd-node-app .
docker run -d -p 3000:3000 --name cicd-node-app cicd-node-app
curl http://localhost:3000/health
```

Deploy server (Terraform) creates an RSA key pair, a security group (HTTP 80 from anywhere, SSH 22 from the Jenkins machine's IP) and a `t2.micro` that installs Docker on first boot:

```bash
cd infra
cp terraform.tfvars.example terraform.tfvars   # set ssh_allowed_cidr to your public IP /32
terraform init
terraform apply
terraform output                               # public IP, SSH command, private key path
```

The private key is written to `infra/keys/` (gitignored) and goes into the Jenkins `ec2_ssh` credential. Run `terraform destroy` when you are done.

The full setup (Jenkins install, plugins, credentials, job), troubleshooting and teardown are in [RUNBOOK.md](RUNBOOK.md). The EC2 host used for the screenshots has been destroyed; the runbook explains how to recreate it.

## Design decisions and trade-offs
- **Builds run in disposable containers:** no Node install on the Jenkins machine and a clean environment each time, at the cost of mounting the Docker socket.
- **Multi-stage Dockerfile:** the runtime image has production dependencies only, runs as the non-root `node` user and has a health check. Tests run in a separate `test` stage.
- **Trivy with `--ignore-unfixed`:** the gate only fails on issues that can be fixed, which keeps it from blocking on unpatchable findings.
- **Access token instead of password:** Docker Hub login uses a Read & Write token, and `docker logout` runs after every build.
- **Known limitations:** HTTP only with no TLS; the `jenkins` user is in the `docker` group (effectively root on that machine); builds run on the controller rather than separate agents; the generated SSH key is also kept in the local Terraform state, which must not be committed; the host key is trusted on first connection.

## Repository layout

| Path | What |
|---|---|
| `src/` | Express app (`app.js`) and server entry point (`server.js`) |
| `tests/` | Unit tests (Jest + Supertest) |
| `Dockerfile` | Multi-stage build: deps, test, runtime |
| `Jenkinsfile` | The pipeline |
| `infra/` | Terraform for the EC2 deploy server and key pair |
| `RUNBOOK.md` | Setup, operation, rollback, security and troubleshooting |
| `screenshots/` | [Evidence](screenshots/README.md): tools, pipeline run, deployment |

---
Built during the AmaliTech DevOps programme.
