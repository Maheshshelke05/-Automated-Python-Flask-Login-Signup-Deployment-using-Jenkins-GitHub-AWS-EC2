# 🚀 Automated Python Flask Login/Signup Deployment using Jenkins, GitHub & AWS EC2  

## 📘 Project Summary  
This project demonstrates **end-to-end automation** using Jenkins CI/CD pipeline.  
It takes your **Flask-based animated login/signup web app**, pushes it to **GitHub**, and automatically deploys it on an **AWS EC2 server** — with **no manual steps needed** after code push.  

---

## 🧩 Components Used  

| Component | Purpose |
|------------|----------|
| **Flask (Python)** | Backend framework to create login/signup logic and serve HTML |
| **HTML, CSS, JS** | Frontend animation for signup/login UI |
| **SQLite3** | Lightweight local database for storing user credentials |
| **Git & GitHub** | Version control and remote repository |
| **Jenkins** | Continuous Integration and Deployment (CI/CD) automation tool |
| **AWS EC2** | Cloud server to host and run your Flask web app |
| **SSH Key (jenkinskey)** | Secure authentication for Jenkins → EC2 communication |

---

## ⚙️ Complete Workflow  

Let’s break down what exactly happens in my project 👇  

### 🧱 Step 1: Develop the Flask Application  

- You created a **Python Flask app (`app.py`)** which includes both **backend logic** and **frontend HTML, CSS, JS** in the same file.  
- The UI features **animated login and signup** with social icons and transitions.  
- The backend uses `sqlite3` for storing user credentials (username, email, password).  

Example command to run locally:  
```bash
python3 app.py
```
Access on browser:
```
http://127.0.0.1:5000
```

---

### 💾 Step 2: Push Code to GitHub  

Once local testing is done, you pushed the project to GitHub for version control.  
```bash
git init
git add .
git commit -m "Initial commit - Flask animated login/signup"
git branch -M master
git remote add origin https://github.com/Maheshshelke05/pythonapp.git
git push -u origin master
```

Your GitHub repo:  
👉 [https://github.com/Maheshshelke05/pythonapp](https://github.com/Maheshshelke05/pythonapp)

---

### ⚡ Step 3: Jenkins Setup (On Ubuntu or EC2)  

1. **Install Jenkins** (if not already):  
   ```bash
   sudo apt update
   sudo apt install openjdk-17-jdk -y
   curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo tee        /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc]        https://pkg.jenkins.io/debian-stable binary/ | sudo tee        /etc/apt/sources.list.d/jenkins.list > /dev/null
   sudo apt update
   sudo apt install jenkins -y
   ```

2. **Access Jenkins UI**  
   - URL: `http://<jenkins-server-ip>:8080`  
   - Unlock Jenkins using:  
     ```bash
     sudo cat /var/lib/jenkins/secrets/initialAdminPassword
     ```

3. **Install Required Plugins:**
   - Git plugin  
   - SSH Agent plugin  
   - Pipeline plugin  
   - GitHub integration  

4. **Add Jenkins SSH Key Credential**
   - Go to: `Manage Jenkins → Credentials → Global → Add Credentials`  
   - Type: SSH Username with private key  
   - ID: `jenkinskey`  
   - Username: `ubuntu`  
   - Private key: paste EC2 `.pem` file contents  

---

### 🧠 Step 4: Jenkins Pipeline Configuration  

In Jenkins → Create a **Pipeline Project** named `pythonapp-deployment`.  

Under **Pipeline script from SCM**:  
- SCM: Git  
- Repository URL: `https://github.com/Maheshshelke05/pythonapp.git`  
- Branch: `master`  
- Script Path: `jenkinsfile`

---

### 🧾 Step 5: Jenkinsfile Explanation  

Here’s what happens in your Jenkins pipeline 👇  

```groovy
pipeline {
    agent any
    environment {
        SSH_CRED = 'jenkinskey'
        SERVER_IP = '172.31.15.241'
        REMOTE_USER = 'ubuntu'
        APP_DIR = '/home/ubuntu/pythonapp'
    }

    stages {
        stage('Clone Repo') {
            steps {
                git url: 'https://github.com/Maheshshelke05/pythonapp.git', branch: 'master'
            }
        }

        stage('Deploy to Server') {
            steps {
                sshagent(credentials: ["${SSH_CRED}"]) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} "mkdir -p ${APP_DIR}"
                    scp -o StrictHostKeyChecking=no Dockerfile README.md app.py requirements.txt test ${REMOTE_USER}@${SERVER_IP}:${APP_DIR}/
                    '''
                }
            }
        }

        stage('Install & Run App') {
            steps {
                sshagent(["${SSH_CRED}"]) {
                    sh '''
                    ssh -o StrictHostKeyChecking=no ${REMOTE_USER}@${SERVER_IP} << 'EOF'
                    sudo apt update -y
                    sudo apt install -y python3-venv python3-pip
                    cd ${APP_DIR}
                    python3 -m venv venv
                    source venv/bin/activate
                    pip install -r requirements.txt
                    nohup python3 app.py &
                    EOF
                    '''
                }
            }
        }
    }
}
```

#### 🔍 Stage-by-Stage Explanation:
1. **Clone Repo** → Jenkins pulls latest code from your GitHub repository.  
2. **Deploy to Server** → Copies your app files (using SSH + SCP) to EC2 instance.  
3. **Install & Run App** →  
   - Installs dependencies  
   - Creates a virtual environment  
   - Starts Flask app in the background  

---

### 💻 Step 6: Access the Deployed App  

Once Jenkins finishes the pipeline successfully:  
- Go to your EC2 public IP and port:  
  ```
  http://<EC2-PUBLIC-IP>:5000
  ```
- Example: `http://13.233.9.29:5000`

You’ll see the animated login/signup interface running live 🌐  

---

### 🖼️ Step 7: Screenshots  

| Step | Screenshot |
|------|-------------|
| Flask Login & Signup UI | ![Login & Signup](./img/Screenshot%202025-11-07%20201808.png) |
| VS Code Project View | ![VSCode](./img/Screenshot%202025-11-07%20201906.png) |
| Jenkinsfile Configuration | ![Jenkinsfile](./img/Screenshot%202025-11-07%20201931.png) |
| Jenkins Build Success | ![Jenkins Success](./img/Screenshot%202025-11-07%20202042.png) |
| GitHub Repository | ![GitHub Repo](./img/Screenshot%202025-11-07%20202123.png) |
| Jenkins Credentials | ![Jenkins Credentials](./img/Screenshot%202025-11-07%20203324.png) |

---

## ✅ Final Output  

After each Git push:
1. Jenkins automatically detects the change.  
2. Pulls latest code from GitHub.  
3. Connects to EC2 → installs → runs the Flask app.  
4. App instantly updates on browser.

🎯 **No manual redeployment needed — CI/CD 100% automated.**

---

## 👨‍💻 Author  

**Mahesh Shelke**  
_AWS & DevOps Engineer_  
📧 Email: [msshelke0505@gmail.com]  
🌐 GitHub: [https://github.com/Maheshshelke05](https://github.com/Maheshshelke05)
