#azure-docker-nginx-site
Azure – Docker – Nginx Website Deployment

### bProject Overview

## This project demonstrates how to deploy a static website on an Azure Linux Virtual Machine using Docker and Nginx.

```bash
The exercise involves transferring website files from a local machine to a remote Linux VM, configuring a Docker 
container to serve the website through Nginx, and establishing the necessary network and firewall rules to make 
the website accessible.

The repository contains the website's HTML, CSS, JavaScript and image assets, allowing anyone to practise the 
deployment process using their own Azure VM.
```


### SUMMARY
|1. CREATE FOLDER INSIDE VM |
2.VERIFY OWNERSHIP |
3.COPY FILES FROM LOCAL MACHINE |
4.SETTING CONTAINER AND FIREWALL |
5.QUICK CHECK |


### On the VM
```bash
sudo apt update
sudo mkdir -p /srv/webapp03
sudo chown $USER:$USER /srv/webapp03
ls -ld /srv/webapp03
```
### On your own machine 
```bash
scp -r -i ~/.ssh/<key_file> ~/lanternriver-website* <user>@<vm_public_ip>:/srv/webapp03/
```
### On the VM
```bash
sudo docker run -d --name web03 -p 8084:80 -v /srv/webapp03:/usr/share/nginx/html:ro nginx
```
### Quick check
```bash
sudo docker exec web03 ls -la /usr/share/nginx/html/
```
### Firewall rules | Add port 8084
```bash
sudo ufw allow 8084/tcp
sudo ufw status
```
### Testing inside VM
```bash
curl -I http://localhost:8084
```

```bash
sudo docker ps | grep web03
sudo docker update --restart unless-stopped web03
```
