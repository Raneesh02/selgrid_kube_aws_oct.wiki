# QA Infra Workshop - Local Setup Guide

## Prerequisites

To follow this workshop, you need to set up a few tools and ensure your environment is ready for the tasks. The instructions below cover both **Windows** and **macOS** systems.

---

### 1. GitHub Account and GitHub Actions

- **Sign Up / Log In:**  
  Ensure you have an active [GitHub](https://github.com) account.

- **Check GitHub Actions Usage:**  
  Ensure you have sufficient GitHub Actions minutes. You can check this by:
  - Navigating to your GitHub repository
  - Click on **Settings** > **Actions** > **Usage**

---

### 2. Git Setup

- **Windows:**
  1. Download and install Git from [Git for Windows](https://git-scm.com/download/win).
  2. Open Git Bash and configure Git:
     ```bash
     git config --global user.name "Your Name"
     git config --global user.email "youremail@example.com"
     ```
  3. Clone a repository, pull and push to ensure everything is set up:
     ```bash
     git clone https://github.com/your-username/your-repo.git
     cd your-repo
     git pull
     git push
     ```

- **macOS:**
  1. Install Git using Xcode Command Line Tools:
     ```bash
     xcode-select --install
     ```
  2. Configure Git:
     ```bash
     git config --global user.name "Your Name"
     git config --global user.email "youremail@example.com"
     ```
  3. Clone a repository, pull, and push:
     ```bash
     git clone https://github.com/your-username/your-repo.git
     cd your-repo
     git pull
     git push
     ```

---

### 3. Docker Desktop Installation

- **Windows:**
  1. Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) for Windows.
  2. Run the Docker Desktop application.
  3. Test by running a demo container:
     ```bash
     docker run hello-world
     ```

- **macOS:**
  1. Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) for macOS.
  2. Launch Docker Desktop.
  3. Test with a demo container:
     ```bash
     docker run hello-world
     ```

---

### 4. Install `kubectl` and Start Local Kubernetes Cluster

- **Windows:**
  1. Install `kubectl` using PowerShell:
     ```bash
     choco install kubernetes-cli
     ```
  2. Start the local Kubernetes cluster in Docker Desktop:
     - Open Docker Desktop settings
     - Enable Kubernetes under **Kubernetes** tab
  3. Verify the cluster is running:
     ```bash
     kubectl cluster-info
     ```

- **macOS:**
  1. Install `kubectl`:
     ```bash
     brew install kubectl
     ```
  2. Enable Kubernetes in Docker Desktop settings.
  3. Verify the cluster:
     ```bash
     kubectl cluster-info
     ```

---

### 5. Install Helm and Test with a Demo Chart

- **Windows:**
  1. Install Helm using PowerShell:
     ```bash
     choco install kubernetes-helm
     ```
  2. Verify Helm installation:
     ```bash
     helm version
     ```
  3. Install a demo Helm chart (NGINX):
     ```bash
     helm repo add bitnami https://charts.bitnami.com/bitnami
     helm install my-nginx bitnami/nginx
     ```

- **macOS:**
  1. Install Helm:
     ```bash
     brew install helm
     ```
  2. Verify Helm:
     ```bash
     helm version
     ```
  3. Install a demo chart:
     ```bash
     helm repo add bitnami https://charts.bitnami.com/bitnami
     helm install my-nginx bitnami/nginx
     ```

---

### 6. AWS Account Setup

1. Register for an [AWS Account](https://aws.amazon.com).
2. Enable billing by adding a valid payment method.
3. Launch an EC2 instance:
   - Go to the AWS Management Console, select **EC2**, and follow the steps to spin up a machine.

---

### 7. Generate IAM Access Key and Secret

1. Navigate to the IAM Console in AWS.
2. Create a new user with programmatic access.
3. Generate an **Access Key ID** and **Secret Access Key** for use with AWS CLI or SDK.
