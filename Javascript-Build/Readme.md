# 🚀 Advanced Angular Application Development and Deployment Across Two Virtual Machines (VMs)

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

## 🧩 Step 1: Setting Up VM1 (Development VM)

### ⚙️ 1.1 VM1 Configuration
```
sudo apt -y update
sudo apt -y upgrade
sudo vi /etc/hostname
```
✅ Description: Updates all system packages and assigns hostname as vm1-dev.

## ⚡ 1.2 Install Node.js, npm, and Angular CLI

```
sudo apt install nodejs npm -y
node -v
npm -v
sudo npm install -g @angular/cli
```
✅ Ensure versions:

Node.js ≥ 18.x

npm ≥ 9.x

Angular CLI ≥ 17.x

## 📦 1.3 Clone the Repository
```
git clone https://github.com/mrtechreddy/Angular-Calc-App.git
cd AngularCalculator
```
🖼️ Screenshot 1: Terminal showing successful clone and directory structure.

## ⚙️ 1.4 Install Project Dependencies

```
npm install
```
🖼️ Screenshot 2: Terminal showing successful installation of dependencies.

## 🏗️ 1.5 Build the Angular Application

```
sudo ng build --prod

```
🖼️ Screenshot 3: Terminal showing successful build and creation of the dist/ folder.

## 🌐 Step 2: Setting Up VM2 (Deployment VM)
⚙️ 2.1 VM2 Configuration

```
sudo apt -y update
sudo apt -y upgrade
sudo vi /etc/hostname

```
✅ Description: Updates system packages and sets hostname as vm2-prod.

## 🌍 2.2 Install Nginx

```
sudo apt install nginx -y
sudo systemctl status nginx

```

🖼️ Screenshot 4: Successful installation of Nginx.
🖼️ Screenshot 5: Nginx service status showing active (running).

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

🖼️ Screenshot 6: Terminal showing successful transfer.

✅ 3.2 Verify the Transfer
On VM2, verify files:

ls /var/www/html/
🖼️ Screenshot 7: Terminal showing all Angular build files present in /var/www/html/.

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
🖼️ Screenshot 8: Nginx configuration file showing updated SPA settings.

🔄 4.2 Restart Nginx

```
sudo systemctl restart nginx
```

🖼️ Screenshot 9: Terminal confirming Nginx restart.

🔍 Step 5: Verify the Application on VM2
🌐 5.1 Testing the Deployment
Open your browser and visit:

```
http://<vm2-ip>
```
✅ You should see the Angular Calculator Application running successfully.

🖼️ Screenshot 10: Browser displaying the Angular Calculator on VM2.

