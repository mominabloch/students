# Student Task Manager — CI/CD + Docker + VMware Kali

This project uses the supplied HTML, CSS and JavaScript files. It is a static frontend;
tasks are saved in the browser's localStorage. There is no backend/database.

## Included
- `Dockerfile`: packages the site using Nginx.
- `.github/workflows/ci.yml`: builds and pushes the Docker image to Docker Hub.
- `.github/workflows/cd.yml`: deploys the image on a VMware Kali VM using a self-hosted GitHub Actions runner.

## 1. GitHub / Docker Hub
In GitHub repository Settings → Secrets and variables → Actions, create:
- `DOCKERHUB_USERNAME`: your Docker Hub username.
- `DOCKERHUB_TOKEN`: Docker Hub personal access token with Read & Write access.

Create a Docker Hub repository named `student-task-manager`. Do not put the token in any code/file.

Push all project files to the `main` branch. CI publishes:
`YOUR_DOCKERHUB_USERNAME/student-task-manager:latest`

## 2. Prepare Kali VM
Inside Kali terminal:
```bash
sudo apt update
sudo apt install -y docker.io curl git
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```
Log out and back in, then check `docker --version` and `docker ps`.

## 3. Configure GitHub self-hosted runner on Kali
The CD workflow needs a self-hosted runner because GitHub-hosted runners cannot normally access a private VMware VM IP.
1. In the GitHub repository go to Settings → Actions → Runners → New self-hosted runner.
2. Choose Linux and follow the exact commands shown by GitHub to download and configure the runner on Kali.
3. Keep default labels `self-hosted`, `linux`, `x64`.
4. Start it and, for continuous deployment, configure it as a service using GitHub's displayed instructions. Keep the VM on and online.
5. Ensure the runner user can run Docker; restart the runner after changing group membership.

## 4. Test deployment
Push a commit to `main`. After CI succeeds, CD should run on the Kali runner and replace the container.
On Kali:
```bash
docker ps
docker logs student-task-manager
curl http://localhost:8080
```
Open a browser inside Kali at `http://localhost:8080`.

To access from the host computer, run `hostname -I` in Kali and try `http://KALI_VM_IP:8080` from the host. VMware NAT/host-only/bridged settings may affect access.

## Troubleshooting
- CI login fails: verify both secret names and token permissions.
- CD stays queued: the self-hosted runner must be online with labels `self-hosted`, `linux`, `x64`.
- Docker permission denied: log out/in after adding the user to the docker group, and restart the runner.
