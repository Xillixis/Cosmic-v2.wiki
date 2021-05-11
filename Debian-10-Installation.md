<h3>Step 1 — Update Linux Packages</h3>
<pre><code>sudo apt update</code></pre>
<h3>Step 2 — Installing MariaDB</h3>
<pre><code>sudo apt install mariadb-server</code></pre>
<pre><code>sudo mysql_secure_installation</code></pre>
<h3>Step 3 — MariaDB Configuration</h3>
<pre><code>sudo mariadb</code></pre>
<pre><code>GRANT ALL ON *.* TO 'root'@'localhost' IDENTIFIED BY 'root' WITH GRANT OPTION;</code></pre>
<pre><code>GRANT ALL ON *.* TO 'root'@'IP' IDENTIFIED BY 'PASSWORD' WITH GRANT OPTION;</code></pre>
<pre><code>FLUSH PRIVILEGES;</code></pre>
<pre><code>exit;</code></pre>
<h3>Step 4 - Allow MariaDB Remote Connection</h3>
<pre><code>sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf</code></pre>
<p>Open the 50-server.cnf file and replace this code below</p>
<pre><code>bind-address            = 127.0.0.1</code></pre>
<p>To this</p>
<pre><code>bind-address            = 0.0.0.0</code></pre>
<pre><code>systemctl restart mariadb</code></pre>
<h3>Step 5 — Installing PHP</h3>
<pre><code>sudo apt update</code></pre>
<pre><code>sudo sudo apt upgrade -y &amp;&amp; sudo reboot</code></pre>
<pre><code>sudo apt -y install lsb-release apt-transport-https ca-certificates </code></pre>
<pre><code>sudo wget -O /etc/apt/trusted.gpg.d/php.gpg https://packages.sury.org/php/apt.gpg</code></pre>
<pre><code>echo "deb https://packages.sury.org/php/ $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/php.list</code></pre>
<pre><code>sudo apt update</code></pre>
<pre><code>sudo apt upgrade</code></pre>
<pre><code>sudo apt install php8.0-common php8.0-mysql php8.0-xml php8.0-xmlrpc php8.0-curl php8.0-gd php8.0-imagick php8.0-cli php8.0-dev php8.0-imap php8.0-mbstring php8.0-opcache php8.0-soap php8.0-zip php8.0-intl php8.0-fpm -y</code></pre>
<h3>Step 6 — Installing Nginx</h3>
<pre><code>sudo apt-get install nginx</code></pre>
<pre><code>sudo mkdir -p /var/www/your_domain</code></pre>
<pre><code>sudo chown -R $USER:$USER /var/www/your_domain</code></pre>
<pre><code>sudo chmod -R 755 /var/www/your_domain</code></pre>
<pre><code>sudo nano /etc/nginx/sites-available/your_domain</code></pre>
<pre><code>server
{
  listen 80;
  listen [::]:80;
  root /var/www/your_domain/public;
  index index.php index.html index.htm;

  server_name your_domain www.your_domain;

  location /
  {
    try_files $uri $uri/ /index.php?$query_string;
  }

  location ~ \.php$
  {
    include snippets/fastcgi-php.conf;
    fastcgi_pass unix:/var/run/php/php8.0-fpm.sock;
  }

}
server
{
  listen 80 default_server;
  listen [::]:80 default_server;
  server_name "";
  return 444;
  root /var/www/your_domain/public;
  index index.php index.html;
  location /
  {
    return 444;
  }
}
</code></pre>
<pre><code>sudo ln -s /etc/nginx/sites-available/your_domain /etc/nginx/sites-enabled/</code></pre>
<pre><code>sudo nano /etc/nginx/nginx.conf</code></pre>
<p>Open the nginx.conf file and replace this code below</p>
<pre><code>#server_names_hash_bucket_size 64;</code></pre>
<p>To this</p>
<pre><code>server_names_hash_bucket_size 64;</code></pre>
<pre><code>sudo nginx -t</code></pre>
<pre><code>sudo systemctl restart nginx</code></pre>
<h3>Step 7 — Installing Cosmic</h3>
<pre><code>sudo apt-get install unzip</code></pre>
<p>Insert Cosmic inside "/var/www/your_domain/"</p>
<pre><code>unzip filename.zip</code></pre>
<pre><code>sudo chmod 777 App</code></pre>
<pre><code>sudo chmod 777 public</code></pre>
<pre><code>sudo chmod 777 public/tmp</code></pre>
<pre><code>sudo chmod 777 public/tmp/1aff360c13b13c1319283015b68b6624.cache</code></pre>
<h3>Step 8 — Installing Composer</h3>
<pre><code>sudo apt install git</code></pre>
<pre><code>cd ~</code></pre>
<pre><code>curl -sS https://getcomposer.org/installer -o composer-setup.php</code></pre>
<p>Get your hash at Composer Public Keys / Checksums and replace the HASH below</p>
<pre><code>php -r "if (hash_file('SHA384', 'composer-setup.php') === 'HASH') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
</code></pre>
<pre><code>cd /var/www/your_domain</code></pre>
<pre><code>composer update</code></pre>