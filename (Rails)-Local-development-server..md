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

### Nginx

Add a new `site-available` in your nginx configuration, usually found under `/usr/local/etc/nginx`.

`touch /usr/local/etc/nginx/sites-available/[your-app].test`

Paste the following content in the file. It assumes that your Rails server is running on port 3000, the webpack dev server on port 3035, and that the cert/key generated in the last step are in the root of your repo directory. 

``` 
upstream [your-app] {
  server 127.0.0.1:3000;
}

upstream webpack_dev_server {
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
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_pass_request_headers on;

    proxy_buffering off;
    proxy_redirect off;
    break;
  }

  location /sockjs-node {
    proxy_pass https://webpack_dev_server;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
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


