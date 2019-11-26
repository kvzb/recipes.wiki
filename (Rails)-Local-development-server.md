## Objective

Local development environment supporting running a modern (v5+, ActionCable, Webpacker) Rails app in a macOS environment, with .test domain, self-signed certificate, process manager.

## Tools

- Nginx
- [dnsmasq](http://www.thekelleys.org.uk/dnsmasq/doc.html): local DNS routing.
- [Hivemind](https://github.com/DarthSim/hivemind): processs manager (similar to Foreman).
- [Overmind](https://github.com/DarthSim/overmind): extra features for Hivemind.
- [mkcert](https://github.com/FiloSottile/mkcert): self-signed certificate toolchain.

Every tool above is available through Brew. Steps below assume they have been successfully installed and any post-install requirements/gotchas are taken care of. Replace any values in [square brackets] by what you need.

## Steps

### Create a trusted certificate & key.

Using `mkcert`, you can generate a certificate and key valid for a specific domain, which will allow you to access your development server through a `[your-app].test` domain in your browser.

`mkcert "*.[your-app].test" [your-app].test`

This command will generate both the certificate and the key. Keep them handy (git-ignored in the app repo), they will be required in the next steps.

### Add the certificate to your keychain.

Open `Keychain.app` and add the newly created certificate. Once added, you will need to right-click the certificate, `read info` and under 'Trust', choose 'Always approve'.

### Nginx

**Note: you will need to run nginx with `sudo`, it's necessary to listen to default http ports (80/443).**

Create or amend Nginx's default configuration with the following: 

```
user [your system username] staff;
worker_processes auto;
pid /usr/local/etc/nginx/nginx.pid;

events {
	worker_connections 768;
	# multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	# server_tokens off;

	# server_names_hash_bucket_size 64;
	# server_name_in_redirect off;

	include /usr/local/etc/nginx/mime.types;
	default_type application/octet-stream;

	##
	# SSL Settings
	##

	ssl_protocols TLSv1 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE
	ssl_prefer_server_ciphers on;

	##
	# Logging Settings
	##

	access_log /usr/local/etc/nginx/log/access.log;
	error_log /usr/local/etc/nginx/log/error.log;

	##
	# Gzip Settings
	##

	gzip on;

	# gzip_vary on;
	# gzip_proxied any;
	# gzip_comp_level 6;
	# gzip_buffers 16 8k;
	# gzip_http_version 1.1;
	# gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

	##
	# Virtual Host Configs
	##

	include /usr/local/etc/nginx/conf.d/*.conf;
	include /usr/local/etc/nginx/sites-enabled/*;
}
```

If necessary, create both `access.log` & `error.log` and make them writable.

Add a new `site-available` in your nginx configuration, usually found under `/usr/local/etc/nginx`.

`touch /usr/local/etc/nginx/sites-available/[your-app].test`

Paste the following content in the file. It assumes that your Rails server is running on port 3000, the webpack dev server on port 3035, and that the cert/key generated in the last step are in the root of your repo directory. 

``` 
upstream [your-app] {
  server 127.0.0.1:3000;
}

upstream [your-app]_webpack_dev_server {
  server 127.0.0.1:3035;
}

server {
  listen 443 ssl;
  server_name [your-app].test;
  ssl_certificate      [repo-directory]/[your-app].test.pem;
  ssl_certificate_key  [repo-directory]/[your-app].test-key.pem;
  ssl_ciphers          HIGH:!aNULL:!MD5;

  root [repo-directory]/public;

  error_log [repo-directory]/log/nginx.error.log;
  access_log [repo-directory]/log/nginx.access.log;

  client_max_body_size 4G;
  keepalive_timeout 10;


  location / {
    try_files $uri/index.html $uri.html $uri @app;
  }

  location @app {
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_read_timeout 300s;

    proxy_pass http://[your-app];
  }

  location /cable {
    proxy_pass http://[your-app];
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass_request_headers on;

    proxy_buffering off;
    proxy_redirect off;
    break;
  }

  location /sockjs-node {
    proxy_pass https://[your-app]_webpack_dev_server;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass_request_headers on;

    proxy_buffering off;
    proxy_redirect off;
    break;
  }

}
```
Next, symlink this file to the `sites-enabled` sibling directory.

`ln -s /usr/local/etc/nginx/sites-available/[your-app].test /usr/local/etc/nginx/sites-enabled/[your-app].test`

Restart nginx.

### dnsmasq

Next, we'll add a redirection rule in dnsmasq's config file: `/usr/local/etc/dnsmasq.conf`.

`address=/.test/127.0.0.1`

This will instruct it to redirect traffic to any .test domain to localhost. Restart dnsmasq after.

Next create a resolver file: `sudo touch /etc/resolvers/test`. In this file, paste the following: `nameserver 127.0.0.1`. 

You might need to restart your computer after this step.

### Rails configuration

Your application development environment should generally use the chosen domain where `localhost:3000` is the default, and https protocol everywhere. 

Specifically: 

```
Rails.application.routes.default_url_options = {
      protocol: 'https',
      host: '[your-app].test'
    }
```

```
config.force_ssl = true
```

For Rails 6+:

```
config.hosts << '[your-app].test'
```

### ActionCable configuration

in `config/environments/development.rb`:

```
config.action_cable.url = "wss://[your-app].test/cable"
config.action_cable.allowed_request_origins = %w(https://[your-app].test)
```

Use the same host where you initialize Cable in your front-end.

### Webpacker

This configuration relies on a recently released version (v4.2.0) of Webpacker. It makes the same assumptions as the nginx configuration above.

in `config/webpacker.yml`, under `development` :

```
dev_server:
  https:
    key: '[your-app].test-key.pem'
    cert: '[your-app].test.pem'
  host: localhost
  port: 3035
  public: [your-app].test
  inline: true
  overlay: true
  compress: true
  disable_host_check: true
  use_local_ip: false
  quiet: false
  headers:
    'Access-Control-Allow-Origin': '*'
```

### Hivemind / Overmind

If your app doesn't already use one, create a `Procfile` at the root of your application directory. Below is an example, replace accordingly with your own dependencies.

```
web: bin/rails s puma
jobs: bundle exec sidekiq -t 10
assets: bin/webpack-dev-server
```

You can then start the application with `overmind start`. At this point, you should have a fully secure development server running (app server and webpack dev server).