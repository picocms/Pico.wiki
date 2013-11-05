This is a sample Nginx configuration (unverified):

    location / {
        index       index.html index.htm index.php;
        try_files   $uri @pico;
    }
    
    location @pico {
        rewrite     ^(.*)$ /index.php;
    }
