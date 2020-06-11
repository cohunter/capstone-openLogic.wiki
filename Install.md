# Installation

Mostly installation can be done by running the `install.sh` script on an Ubuntu 20.04 LTS server instance. This document describes the installation steps in detail, for use-cases such as doing the installation manually or better understanding the system.



The objective for this installation method is to provide high performance for the lowest cost. This can be achieved by a 'single-server' deployment method. For one class, a tiny VPS will do well. For greater density of users, a dedicated server can be used.



There are three main components to the web app:

1. Front-end
2. Backend part #1 (php7)
3. Backend part #2 (Go)

Additionally, there are custom systemd services:

- git-hook.service
  - Runs git-hook.sh under a limited user-account, responsible for updating the front-end and back-end code and redeploying after changes are pushed to GitHub.
- backend.service
  - Runs the backend part #2 for the 'live' site.
- backend-dev.service
  - Runs the backend part #2 for the 'dev' site. Passes the argument '-port 8081' to the backend when starting it, such that the dev instance and live instance can run on the same server.



## Front-end

You can use any webserver (e.g. Caddy, Apache, Nginx, ...).

The front-end is static HTML, CSS, and JavaScript. It communicates with the backends via AJAX requests, and so may optionally be hosted separately. For example, the front-end could be hosted using [GitHub Pages](https://pages.github.com), even [using your own domain](https://help.github.com/en/github/working-with-github-pages/about-custom-domains-and-github-pages).

For the simplest single-server setup, though, the webserver must be able to operate as a reverse proxy.

The install script performs these actions relating to the front-end:

1. Install and configure nginx

   1. Install nginx via the package manager: `apt install nginx`

   2. Create two directories, one for the 'live' and one for the 'dev' site:

      1. `/var/www/live/public_html`
      2. `/var/www/dev/public_html`

   3. Comment out the default nginx site: `sed -i 's/^/#/' /etc/nginx/sites-enabled/default`

   4. Add a server block to the default site, which listens for HTTP requests and rejects the requests if they do not include a 'Host' header which matches another configured site:

      1. ````nginx
         server {
             listen 80 default_server;
             listen [::]:80 default_server;
             return 444;
         }
         ````

   5. Copy the [live.conf](https://github.com/cohunter/capstone-openLogic/blob/master/installer_files/live.conf) and [dev.conf](https://github.com/cohunter/capstone-openLogic/blob/master/installer_files/dev.conf) files from the installer_files directory to `/etc/nginx/sites-enabled`, replacing the LIVE_DOMAIN and DEV_DOMAIN placeholders with the 'live' and 'dev' domain/subdomains.

   6. Replace `#LISTEN_HERE` with either:

      1. `listen 80;` if the sites should run on HTTP only, or
      2. `listen 443 ssl;` if the sites should use HTTPS

   7. Install the SSL/TLS certificates:

      1. Using LetsEncrypt? Follow [these directions](https://certbot.eff.org/lets-encrypt/ubuntufocal-nginx). 

         1. ````bash
            apt update
            apt install software-properties-common
            add-apt-repository universe
            apt update
            
            apt install certbot python3-certbot-nginx
            
            certbot --nginx
            ````

      2. Using Cloudflare? Follow [these directions](https://support.cloudflare.com/hc/en-us/articles/115000479507-Managing-Cloudflare-Origin-CA-certificates).

   8. Test your nginx config: `nginx -t && nginx -s reload`

2. Install an initial copy of the frontend files to the public_html directories:

   1. `cp frontend/*.html frontend/*.js frontend/*.css /var/www/live/public_html`
   2. `cp frontend/*.html frontend/*.js frontend/*.css /var/www/dev/public_html`



## Backend Part #1 (php7)

1. Install php7 and the mbstring module:

   1. `apt install php-fpm php-mbstring`
   2. By default, the Ubuntu 20.04 php-fpm package creates a unix socket which listens for fcgi requests. The socket is located at: `/var/run/php/php-fpm.sock;`

2. Configure nginx to pass php requests to the unix socket:

   1. This configuration is already included in the `live.conf` and `dev.conf` files.

   2. ````nginx
      location = /checkproof.php {
              # Prevent HTTPoxy
              fastcgi_param HTTP_PROXY "";
      
              # Pass to php-fpm via unix socket
              fastcgi_pass unix:/var/run/php/php-fpm.sock;
      
              # Specify SCRIPT_FILENAME
              fastcgi_param SCRIPT_FILENAME $document_root/checkproof.php;
              include fastcgi_params;
      }
      ````

   3. Note that this particular configuration allows running only a single, specific php file: `checkproof.php`. This is all that the web app needs to work.

## Backend Part #2 (Go)

todo

