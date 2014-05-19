This is a sample Nginx configuration:

    location / {
        index       index.php index.html index.htm;
        try_files $uri $uri/ /index.php?$args;
    }