## 🚀 Advanced Angular Application Development and Deployment Across Two Virtual Machines (VMs)

## 🎯 Objective

Students will:
- Develop an **Angular Calculator Application** on **VM1 (Development VM)**.
- Deploy the Angular application to **VM2 (Deployment VM)** using **Nginx**.
- Configure Nginx for **Single Page Application (SPA)** handling.
- Document every step with **screenshots**, **error resolutions**, and **configuration details**.
- Troubleshoot and ensure successful deployment accessible via **VM2’s Public IP**.

---

## 🖥️ VM Overview

| VM | Purpose | Description |
|----|----------|--------------|
| **VM1** | Development | Build the Angular Calculator application |
| **VM2** | Deployment | Deploy the built Angular app using Nginx |

---
## Build And Deploy Server

<img width="1361" height="253" alt="instances" src="https://github.com/user-attachments/assets/73ed208c-8909-4f7e-8619-5e841193ee05" />

## 🧩 Step 1: Setting Up VM1 (Development VM)

### ⚙️ 1.1 VM1 Configuration
```
sudo apt -y update
sudo apt -y upgrade
sudo vi /etc/hostname
```

<img width="1103" height="495" alt="build-connect" src="https://github.com/user-attachments/assets/a6635fd4-ef50-48fd-ac8d-6e465e695984" />

<img width="296" height="29" alt="hostname-changed" src="https://github.com/user-attachments/assets/c33f090b-d116-4284-89a6-44ae4d92193d" />


✅ Description: Updates all system packages and assigns hostname as vm1-dev.

## ⚡ 1.2 Install Node.js, npm, and Angular CLI

```
sudo apt install nodejs npm -y
node -v
npm -v
sudo npm install -g @angular/cli
```
<img width="1370" height="158" alt="install nodejs" src="https://github.com/user-attachments/assets/fb0bd5ce-1a37-49ec-8077-819f24aca68c" />


✅ Ensure versions:

Node.js ≥ 18.x

npm ≥ 9.x

Angular CLI ≥ 17.x

## 📦 1.3 Clone the Repository
```
git clone https://github.com/mrtechreddy/Angular-Calc-App.git
cd AngularCalculator
```

<img width="1155" height="294" alt="git clone" src="https://github.com/user-attachments/assets/d005fe52-d7cb-463e-b4a1-59c5a89c5375" />

🖼️ Screenshot : Terminal showing successful clone and directory structure.

## ⚙️ 1.4 Install Project Dependencies

```
npm install
```

<img width="1578" height="249" alt="npm install" src="https://github.com/user-attachments/assets/f538f32b-5d24-4f88-ae2c-2cd10bb73b43" />

🖼️ Screenshot : Terminal showing successful installation of dependencies.

## 🏗️ 1.5 Build the Angular Application

```
sudo ng build --prod

```

<img width="1586" height="767" alt="javascript success" src="https://github.com/user-attachments/assets/1084c590-6e43-4b7b-b70c-eca081247c97" />

<img width="1599" height="110" alt="dist folder created" src="https://github.com/user-attachments/assets/fc308d39-1761-400b-b005-41d806110ff8" />

<img width="616" height="154" alt="files created" src="https://github.com/user-attachments/assets/76a601d8-2e25-45ef-af0a-571f46dc21ae" />



🖼️ Screenshot : Terminal showing successful build and creation of the dist/ folder.

## 🌐 Step 2: Setting Up VM2 (Deployment VM)
⚙️ 2.1 VM2 Configuration

```
sudo apt -y update
sudo apt -y upgrade
sudo vi /etc/hostname

```

<img width="953" height="156" alt="deploy-server" src="https://github.com/user-attachments/assets/4e0c0769-f68c-4522-96b5-430a69f13d97" />

<img width="1531" height="98" alt="file transfer" src="https://github.com/user-attachments/assets/58eb92b5-60d3-4a13-9eb7-609d01e2197a" />


<img width="996" height="227" alt="file transfered to deploy-server" src="https://github.com/user-attachments/assets/6fb9bba6-0570-44fb-bc4e-39e60d6bb09c" />


✅ Description: Updates system packages and sets hostname as vm2-prod.

## 🌍 2.2 Install Nginx

```
sudo apt install nginx -y
sudo systemctl status nginx

```

<img width="919" height="177" alt="install-nginx" src="https://github.com/user-attachments/assets/c8f5e15a-a8b8-4681-b57c-f2c29c4e06ba" />


<img width="1599" height="729" alt="nginx-started" src="https://github.com/user-attachments/assets/1db1fd49-a7a6-4f6e-a027-a4e4514f164e" />


🖼️ Screenshot : Successful installation of Nginx.
🖼️ Screenshot : Nginx service status showing active (running).

## 📤 Step 3: Transfer the Angular Application to VM2
📁 3.1 Transfer Build Files
On VM1, navigate to the build directory:

```
cd dist/angularCalc

```

Use scp to transfer files to VM2:

```
scp -r * username@vm2-ip:/var/www/html/
```
Replace username with your VM2 username and vm2-ip with VM2’s IP address.


<img width="996" height="227" alt="file transfered to deploy-server" src="https://github.com/user-attachments/assets/348f38a1-379d-43f8-ae4d-421a8395c38d" />


✅ 3.2 Verify the Transfer
On VM2, verify files:

ls /var/www/html/

⚙️ Step 4: Configure Nginx on VM2
🛠️ 4.1 Edit Nginx Configuration for Angular SPA
Open Nginx default configuration file:

bash
Copy code
sudo nano /etc/nginx/sites-available/default
Replace contents with:

nginx
Copy code
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    root /var/www/html;
    index index.html;

    server_name _;

    location / {
        try_files $uri $uri/ /index.html;
    }
}

🔄 4.2 Restart Nginx

```
sudo systemctl restart nginx
```


🔍 Step 5: Verify the Application on VM2
🌐 5.1 Testing the Deployment
Open your browser and visit:

```
http://<vm2-ip>
```

<img width="1276" height="792" alt="output" src="https://github.com/user-attachments/assets/842cb289-2266-438f-9c98-1f013576b730" />

✅ You should see the Angular Calculator Application running successfully.



