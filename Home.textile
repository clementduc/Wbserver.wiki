Serveur Web Guillaume -Clement
Introduction
Repot Git : https://github.com/clementduc/serveurWeb.git
Vm Serveur Web : héberge les applications Wordpress et Blogango.
VM Reverse Proxy : utilise NGINX pour servir de reverse proxy 
Définition des Hosts et du Réseau :
IP : 10,0,2,15
Application Hébergées : Wordpress(php),Blogango(Python)

Répartition des services :
Wordpress  → Sous Domaine = b1.local
Blogango  → Sous Domaine = blog.b1.local
MySQL : Base de données pour WordPress 
Sécurisation des Communications :
Génération de certificats auto-signés pour les sous-domaines. 
Utilisation de TLS pour sécuriser les communications. 
Reverse Proxy :
Configuration de NGINX comme reverse proxy pour gérer les demandes et améliorer la sécurité. 
Configuration des Services:
Système d'exploitation : Ubuntu Server 


Installation et Configuration de Wordpress (PHP) :

Dans le terminal :
sudo apt update 
sudo apt install apache2 php libapache2-mod-php mysql-server php-mysql 
sudo apt install wget (si vous ne l’avez pas)
wget -c http://wordpress.org/latest.tar.gz 
tar -xzvf latest.tar.gz 
sudo mv wordpress /var/www/html/ 

Configurer Php :

cd /var/www/html/b1.com 
sudo cp wp-config-sample.php wp-config.php 
sudo nano wp-config.php 
Configuration MySQL :
sudo apt update
sudo apt install mysql-server
sudo mysql_secure_installation ( puis répondre a certaine question pour le mot de passe etc)
sudo mysql -u root -p 

Configuration Apache
<VirtualHost *:80> 
    ServerAdmin admin@b1.com 
    DocumentRoot /var/www/html/wordpress 
    ServerName b1.com
<Directory /var/www/html/wordpress/> 
    AllowOverride All 
</Directory> 
ErrorLog ${APACHE_LOG_DIR}/error.log 
CustomLog ${APACHE_LOG_DIR}/access.log combined 
</VirtualHost> 

et pour activé le site 
sudo a2ensite wordpress.conf 
sudo systemctl reload apache2 

Installation de Blogango
sudo apt update
sudo apt install python3 python3-pip
mkdir ~/blogango
cd ~/blogango
python3 -m venv venv 
source venv/bin/activate
pip install flask (téléchargé dans un environnement virtuel car j’avais un probleme d’acces)
nano app.py

Voici le code du fichier
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Bienvenu sur mon blog'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
Puis créer un fichier systemd pour flask
sudo nano /etc/systemd/system/blogango.service
[Unit]
Description=Gunicorn instance for Blogango
After=network.target

[Service]
User=www-data
Group=www-data
WorkingDirectory=/home/ubuntu/blogango
Environment="PATH=/home/ubuntu/blogango/venv/bin"
ExecStart=/home/ubuntu/blogango/venv/bin/gunicorn --workers 3 --bind 0.0.0.0:5000 app:app

[Install]
WantedBy=multi-user.target
sudo systemctl start blogango
sudo systemctl enable blogango
Configuration de NGINX / Reverse Proxy
sudo apt update
sudo apt install nginx
sudo nano /etc/nginx/sites-available/reverse-proxy.conf
server {
    listen 80;
    server_name b1.com;

    location / {
        proxy_pass http://<IP_VM1>:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 80;
    server_name blog.b1.com;

    location / {
        proxy_pass http://<IP_VM1>:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 443 ssl;
    server_name b1.com;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    location / {
        proxy_pass http://10,0,2,15;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 443 ssl;
    server_name blog.b1.com;

    ssl_certificate /etc/ssl/certs/nginx-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;

    location / {
        proxy_pass http://10,0,2,15:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

Activation du site
sudo ln -s /etc/nginx/sites-available/reverse-proxy.conf /etc/nginx/sites-enabled/ 
sudo systemctl restart nginx 

Génération des certificats TLS
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/nginx/ssl/nginx.key -out /etc/nginx/ssl/nginx.cert
et la configuration pour utilisé les certificats

