# QA Infra Workshop - 7 Step Prereq setup guide

## Prerequisites

To follow this workshop, you need to set up a few tools and ensure your environment is ready for the tasks. The instructions below cover both **Windows** and **macOS** systems.

---

### 1. GitHub Account and GitHub Actions usage => at least 100 minutes

- **Sign Up / Log In:**  
  Ensure you have an active [GitHub](https://github.com) account.

- **Check GitHub Actions Usage:**   (If you have never used it, don't worry you would have the free minutes)
  Ensure you have sufficient GitHub Actions minutes. You can check this by:
  - Navigate to user profile on the top right corner after login
  - Click on **Settings** > **Billing and plans** > **Plans and usage**
  - Scroll down to Actions

<img width="1349" alt="Screenshot 2024-10-30 at 8 44 11 PM" src="https://github.com/user-attachments/assets/5b9b5244-c7b3-4f04-b2ad-703ccdf1ccd6">

_As per my estimate, we should be using less than 100 minutes of this, so it is good if you are having more than that_

---

### 2. Local Repo Setup
Log in to GitHub and fork this repository: https://github.com/Raneesh02/selgrid_kube_aws_oct 

![image](https://github.com/user-attachments/assets/396a9638-5dc3-448a-96c3-bfd26ffca862)

The above step will create a copy of the above repo and add it to your GitHub repositories.

Follow the readme in the forked repo for local repo setup, you should be able to execute the test cases

You should be able to do pull/ push in the forked repo. Try adding / Changing a file and pushing it to your repo.

---

### 3. Docker Desktop Installation

- **Download and run a docker container:**
  1. Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) for your operating system.
  2. Run the Docker Desktop application.
  3. Test by running a demo container:
     ```bash
     docker run hello-world
     ```

For Windows virtualization issues, do below steps in sequential order : 

1. Enable virtualization through bios -  https://support.hp.com/in-en/document/ish_5637142-5637191-16 

2. Enable Windows hyper v feature - https://www.bdrsuite.com/blog/how-to-enable-hyper-v-in-windows-11-and-windows-server-2022/#client 

if above setting is not found then do check: 
https://answers.microsoft.com/en-us/windows/forum/all/missing-optional-features-in-setting-apps-menu-of/31d62e37-ce5c-40cc-bdf3-73b67293c9bb

and let me know which worked for you

### The above one is the most important step for 1st day of our workshop, Please make sure this step is done.
 
---

### 4. Install `kubectl` and Start the Local Kubernetes Cluster

- **Windows:**
  1. Install `kubectl`: https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
  2. Start the local Kubernetes cluster in Docker Desktop:
     - Open Docker Desktop settings
     - Enable Kubernetes under **Kubernetes** tab
  3. Verify the cluster is running:
     ```bash
     kubectl cluster-info
     ```
     If Kubernetes is running correctly, you should see output similar to:
     ```
     Kubernetes control plane is running at https://localhost:6443
     CoreDNS is running at https://localhost:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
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

- **Install and verify helm:**
  1. Install Helm: https://helm.sh/docs/intro/install/
  2. Verify Helm installation:
     ```bash
     helm version
     ```
  3. Install a demo Helm chart (NGINX):
     ```bash
     helm repo add bitnami https://charts.bitnami.com/bitnami
     helm install my-nginx bitnami/nginx
     ```

output should be like this : 

```
Name:
Namespace:
State: deployed

```

---

### 6. AWS Account Setup
**This section will cost you real money. if you close the instance within an hour it will cost less than 50 INR**

1. Register for an [AWS Account](https://aws.amazon.com/resources/create-account/).
2. Enable billing by adding a valid payment method (we will be using paid-tier services).
3. Check if you can launch an EC2 instance:
   - Go to the AWS Management Console, select **EC2**
   - select ubuntu in image type
   - select instance t3.medium (this is a paid tier instance, we will be using same for our workshop as well)
   - Go to the AWS Management Console, select **EC2**
   - create a key-value pair if you don't have already

Follow this if the above is not clear: https://appinventiv.com/blog/steps-to-launch-aws-ec2-instance/

<img width="778" alt="Screenshot 2024-10-30 at 9 15 21 PM" src="https://github.com/user-attachments/assets/f308bae6-27dd-4790-88d8-cee5b1a5a906">

it will take 3-5 minutes to get the instance up and running with the status check complete

<img width="778" alt="Screenshot 2024-10-30 at 9 22 50 PM" src="https://github.com/user-attachments/assets/dc99c41b-44e0-42d8-8132-f5a32b69c4a3">

### Make sure you stop the running EC2 instance as it will cost more money if you forget ( I got to know this the hard way ;) )

_Make sure to choose the closest region to you in the top right corner. This will have billing/ speed impacts. For example for India - ap-south-1 for Mumbai_

---

### 7. Generate IAM Access Key and Secret

1. Search IAM in the AWS console top search bar and navigate to IAM
2. Go to Manage Access keys and create a new user with programmatic access.
3. Generate an **Access Key ID** and **Secret Access Key** for use with AWS CLI or SDK.

Follow this if the above is not clear: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-key-self-managed.html#Using_CreateAccessKey 

<img width="728" alt="Screenshot 2024-10-30 at 9 21 22 PM" src="https://github.com/user-attachments/assets/7839b159-ad8f-4a76-8a9d-0e1e819e731d">


***

## If All of the above is done. Congo!!! your prerequisite is done. Let's see you on the workshop day. 

***



## Recommended System Specifications

To efficiently run all the required software for this QA Infra workshop, including Docker Desktop, Kubernetes, Git, and Helm, the following system specifications are recommended:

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

With these specifications, you'll be able to run Docker Desktop, Kubernetes, Helm, and Git tools smoothly, along with any demo applications required for the workshop.

---

## Recommended Pre-Reads for QA Infra Workshop

To get the most out of the QA Infra Workshop, it's beneficial to familiarize yourself with the following concepts and tools. These resources will help you understand the core technologies we will be using.

### 1. **Version Control with Git and GitHub**
   - [Pro Git Book (Chapters 1-3)](https://git-scm.com/book/en/v2)
   - [GitHub Docs: Getting Started](https://docs.github.com/en/get-started)
   - Key Concepts:
     - Version control basics
     - Cloning, pulling, and pushing code

### 2. **Containers and Docker**
   - [Docker Overview: What is Docker?](https://docs.docker.com/get-started/overview/)
   - [Docker Tutorial: Get Started](https://docs.docker.com/get-started/)
   - Key Concepts:
     - What are containers and why they are useful?
     - Building and running Docker containers
     - Docker Compose and orchestration basics

## 3. **Kubernetes Fundamentals**
   - [Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)
   - [Understanding Kubernetes Architecture](https://kubernetes.io/docs/concepts/overview/components/)
   - [Crash Course Kubernetes youtube](https://www.youtube.com/watch?v=X48VuDVv0do) (I found this super useful)

   - Key Concepts:
     - What is Kubernetes?
     - Deploying applications in a Kubernetes cluster
     - Pods, services, and deployments

## 4. **Helm - Kubernetes Package Manager**
   - [Helm Docs: Introduction](https://helm.sh/docs/intro/)
   - [How Helm Works](https://helm.sh/docs/intro/using_helm/)
   - Key Concepts:
     - What is Helm and how it simplifies Kubernetes management?
     - Installing and using Helm charts
     - Working with Helm repositories

## 5. **AWS (Amazon Web Services) Basics**
   - [AWS Cloud Fundamentals](https://www.geeksforgeeks.org/aws-tutorial/) (This is much detailed, just give it a cursory reading)
   - [AWS EC2 Introduction](https://aws.amazon.com/ec2/getting-started/)
   - [EKS Documentation](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
   - Key Concepts:
     - Creating and managing AWS accounts
     - Launching an EC2 instance
     - EKS Basic idea

## 6. **CI/CD Concepts**
   - [Continuous Integration and Delivery with GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/introduction-to-github-actions)
   - Key Concepts:
     - Building simple pipelines using GitHub Actions
     - Running tests in a CI/CD environment

---

These resources will provide you with a solid foundation to confidently follow along and participate in the workshop activities. Make sure to review the key concepts for each tool!

---

### Be Ready for Action on the workshop day!!!

