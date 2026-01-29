# Orbitfall Server Configuration & Deployment

## Public Information
- **Public IP:** `44.227.36.210`  
- **Current Server Address:** https://orbitfall.space/
- **Dev IP:** `54.187.208.71`
- **Dev Link:** http://54.187.208.71/
---

## Connecting to the EC2 Instance

Note: Both production and dev use the same private key.

1. Open **PuTTY**.
2. Load your **private key (.ppk)** from the google drive folder.
3. SSH to the server’s **public IP**.
4. Log in as: ec2-user


## Deployment Overview

The Orbitfall server is deployed using **Docker**.

- On each push to `main`, a **GitHub Actions build script** runs.
- The project is packaged into a **Docker image**.
- The image is pushed to **Docker Hub**.
- A **GitHub Actions Runner** is installed on the EC2 instance.
- When the Docker image is published, the runner:
1. Pulls the latest image.
2. Stops the old container.
3. Launches the updated container.

---

## Troubleshooting (If the EC2 Instance Goes Down)

### 1. Ensure the GitHub Actions Runner is running
```bash
cd /home/ec2-user/actions-runner/
./run.sh
```

### 2. Verify Docker container status
```bash
sudo docker ps
```

# AWS Management Console Information
### Logging into the management console
Login to the console using this link: https://signin.aws.amazon.com/

Login as IAM user with account alias `orbitfall`

If you have been granted access, your username is your OSU email. Contact Mason for password help.