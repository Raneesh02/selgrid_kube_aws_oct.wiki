# QA Infra Workshop - Local Setup Guide

## Prerequisites

To follow this workshop, you need to set up a few tools and ensure your environment is ready for the tasks. The instructions below cover both **Windows** and **macOS** systems.

---

### 1. GitHub Account and GitHub Actions

- **Sign Up / Log In:**  
  Ensure you have an active [GitHub](https://github.com) account.

- **Check GitHub Actions Usage:**   (If you have never used it, don't worry you would have the free minutes)
  Ensure you have sufficient GitHub Actions minutes. You can check this by:
  - Navigating to your GitHub repository
  - Click on **Settings** > **Actions** > **Usage**

---

### 2. Local Repo Setup
Login to github and fork this repository  : https://github.com/Raneesh02/selgrid_kube_aws_oct 

![image](https://github.com/user-attachments/assets/396a9638-5dc3-448a-96c3-bfd26ffca862)

Above step will create a copy of above repo and add it in your github repositories.

Follow readme in the same repo for local repo setup, You should be able to do pull/ push in the forked repo


---

### 3. Docker Desktop Installation

- **Download and run a docker container :**
  1. Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) for your operating system.
  2. Run the Docker Desktop application.
  3. Test by running a demo container:
     ```bash
     docker run hello-world
     ```

For windows virtualisation issues : https://support.hp.com/in-en/document/ish_5637142-5637191-16 

---

### 4. Install `kubectl` and Start Local Kubernetes Cluster

- **Windows:**
  1. Install `kubectl` : https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
  2. Start the local Kubernetes cluster in Docker Desktop:
     - Open Docker Desktop settings
     - Enable Kubernetes under **Kubernetes** tab
  3. Verify the cluster is running:
     ```bash
     kubectl cluster-info
     ```

- **macOS:**
  1. Install `kubectl`:  https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/
  2. Enable Kubernetes in Docker Desktop settings.
  3. Verify the cluster:
     ```bash
     kubectl cluster-info
     ```

---

### 5. Install Helm and Test with a Demo Chart

- **Install and verity helm:**
  1. Install Helm using PowerShell: https://helm.sh/docs/intro/install/
  2. Verify Helm installation:
     ```bash
     helm version
     ```
  3. Install a demo Helm chart (NGINX):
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

_Make sure to choose closes region in top right corner. This will have billing/ speed impacts_

---

### 7. Generate IAM Access Key and Secret

1. Navigate to the IAM Console in AWS.
2. Create a new user with programmatic access.
3. Generate an **Access Key ID** and **Secret Access Key** for use with AWS CLI or SDK.

---

## Recommended System Specifications

To efficiently run all the required software for this QA Infra workshop, including Docker Desktop, Kubernetes, Git, and Helm , the following system specifications are recommended:

### 1. **Operating System**
   - **Windows:** Windows 10 (64-bit) or higher
   - **macOS:** macOS 11.0 (Big Sur) or higher

### 2. **Processor (CPU)**
   - **Recommended:** Quad-core processor or higher (Intel i5, i7 / AMD Ryzen 5, 7)
   - **Minimum:** Dual-core processor (Intel i3 / AMD Ryzen 3)

### 3. **Memory (RAM)**
   - **Recommended:** 16 GB or higher (to comfortably run multiple containers and local Kubernetes)
   - **Minimum:** 8 GB (for basic usage and testing, but performance may be slower)

### 4. **Storage (Disk Space)**
   - **Recommended:** SSD with at least 256 GB of free space
   - **Minimum:** 100 GB free space (Docker containers, Kubernetes images, and tools like Helm and Git require storage)

### 5. **Graphics**
   - No specific requirements for QA infrastructure, but a dedicated GPU helps with overall system performance.

---

With these specifications, you'll be able to run Docker Desktop, Kubernetes, Helm and Git tools smoothly, along with any demo applications required for the workshop.

