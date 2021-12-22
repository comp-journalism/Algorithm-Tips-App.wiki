Assuming you start with a basic NGINX install from the EC2 repositories, the configuration is very simple. Simply place the following directives in the `server` block of `/etc/nginx/nginx.conf`:

```nginx
location = /api { rewrite ^ /api/; }
location /api { try_files $uri @api; }
location @api {
        include uwsgi_params;
        uwsgi_pass unix:///tmp/api.sock;
}

location / {
        try_files $uri $uri/ /index.html;
}
```

and then restart the server with `service nginx restart`.

In addition these details need to be served from 443 to support https, which is required in order to get Google login to work. 