# Hosting a Static Website on AWS EC2 Using GitHub Actions (CI/CD) NGINX

**Technologies:** AWS EC2 | Ubuntu Server | Nginx | Git | GitHub Actions

## 1. Project Overview

In this project, we will host a static website on an AWS EC2 Ubuntu server using Nginx and automate deployment using GitHub Actions.

Whenever new code is pushed to the GitHub repository, GitHub Actions automatically deploys the updated website to the EC2 instance.

## 2. Requirements

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosting server |
| Ubuntu Server 24.04 LTS | Operating system |
| Git & GitHub | Source code management |
| GitHub Actions | CI/CD automation |
| Nginx | Web server |

## 3. Step 1: Create GitHub Repository

1. Login to GitHub.
2. Click **New Repository**.
3. Enter repository name: `aws-nginx-cicd`.
4. Click **Create Repository**.

## 4. Step 2: Create Your Website

Create a project folder named `ResumeWebsite`.

Project structure:

```text
ResumeWebsite/
│
├── index.html
└── style.css
```

Create your website using HTML and CSS.

## 5. Step 3: Upload Code to GitHub

Open your terminal inside the project folder.

Initialize Git:

```bash
git init
```

Add remote repository:

```bash
git remote add origin https://github.com/YOUR_USERNAME/aws-nginx-cicd.git
```

Add and commit files:

```bash
git add .
git commit -m "Initial Commit"
```

Push code to GitHub:

```bash
git branch -M main
git push -u origin main
```

## 6. Step 4: Create AWS EC2 Instance

Go to AWS Console → EC2 → Launch Instance.

Configure the instance:

- **Instance Name:** Website-Server
- **AMI:** Ubuntu Server 24.04 LTS
- **Instance Type:** t2.micro or eligible alternative
- **Key Pair:** Create a new key pair named `website-key.pem`.

Download the key pair and launch the instance.

## 7. Step 5: Configure Security Group

Allow the following inbound traffic:

| Type | Port | Source |
|---|---|---|
| SSH | 22 | My IP |
| HTTP | 80 | 0.0.0.0/0 |
| HTTPS | 443 | 0.0.0.0/0 |

## 8. Step 6: Connect to EC2

Give permission to your downloaded key:

```bash
chmod 400 website-key.pem
```

Connect to EC2:

```bash
ssh -i website-key.pem ubuntu@YOUR_PUBLIC_IP
```

## 9. Step 7: Update Ubuntu

Update system packages:

```bash
sudo apt update
```

Upgrade packages:

```bash
sudo apt upgrade -y
```

## 10. Step 8: Install Nginx

Install Nginx:

```bash
sudo apt install nginx -y
```

Enable and start Nginx:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check Nginx status:

```bash
sudo systemctl status nginx
```

Nginx should show:

```text
Active: active (running)
```

## 11. Step 9: Test Nginx

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

You should see the default **Welcome to nginx!** page.

This confirms that Nginx is running successfully.

## 12. Step 10: Create Website Directory

Login to EC2 and create the website directory:

```bash
mkdir -p /home/ubuntu/website
```

Verify:

```bash
ls /home/ubuntu
```

## 13. Step 11: Configure GitHub Secrets

Open your GitHub repository.

Navigate to:

**Settings → Secrets and variables → Actions → New repository secret**

Create the following four secrets:

| Secret Name | Value |
|---|---|
| EC2_SSH_KEY | Complete contents of your private PEM file |
| HOST_DNS | EC2 public IP or public DNS |
| USERNAME | ubuntu |
| TARGET_DIR | /home/ubuntu/website |

**Important:** Never upload your private PEM key directly to your GitHub repository.

## 14. Step 12: Create GitHub Actions Workflow

Inside your repository, create the following directory structure:

```text
.github/
└── workflows/
    └── github-actions-ec2.yml
```

## 15. Step 13: Configure GitHub Actions Workflow

Add the following configuration to `github-actions-ec2.yml`:

```yaml
name: Deploy Website to EC2 (Nginx)

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Upload Files to EC2
        uses: easingthemes/ssh-deploy@main
        env:
          SSH_PRIVATE_KEY: ${{ secrets.EC2_SSH_KEY }}
          REMOTE_HOST: ${{ secrets.HOST_DNS }}
          REMOTE_USER: ${{ secrets.USERNAME }}
          TARGET: ${{ secrets.TARGET_DIR }}

      - name: Execute Commands on EC2
        uses: appleboy/ssh-action@v1.2.0
        with:
          host: ${{ secrets.HOST_DNS }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            sudo apt update
            sudo apt install nginx -y

            sudo systemctl enable nginx
            sudo systemctl start nginx

            sudo rm -rf /var/www/html/*
            sudo cp -r /home/ubuntu/website/* /var/www/html/

            sudo systemctl restart nginx
```

## 16. Step 14: Commit and Push Workflow

Open your terminal and execute:

```bash
git add .

git commit -m "Added GitHub Actions workflow"

git push origin main
```

## 17. Step 15: Verify GitHub Actions

1. Open your GitHub repository.
2. Navigate to the **Actions** tab.
3. Select **Deploy Website to EC2 (Nginx)**.
4. Check the workflow execution.

A green checkmark indicates successful deployment.

## 18. Step 16: Access Your Website

Open your browser:

```text
http://YOUR_PUBLIC_IP
```

Your static website is now live on AWS EC2 using Nginx and GitHub Actions.

## 19. Test Automatic Deployment

1. Modify your `index.html` or `style.css`.
2. Save your changes.
3. Push the updated code:

```bash
git add .

git commit -m "Updated website"

git push origin main
```

4. Open GitHub Actions and verify the workflow.
5. Refresh your website.

GitHub Actions will automatically upload the updated files and deploy your website.

---

## Project Outcome

Successfully hosted a static website on AWS EC2 using Nginx and implemented an automated CI/CD pipeline using GitHub Actions.

**Skills Learned:**

- AWS EC2 Instance Configuration
- Ubuntu Server Administration
- Nginx Installation and Configuration
- Git and GitHub
- GitHub Actions
- SSH-Based Remote Deployment
- CI/CD Pipeline Automation
