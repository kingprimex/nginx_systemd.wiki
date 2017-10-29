There is no need to install git on the server, just use the raw github method for pulling the file:

    wget https://raw.githubusercontent.com/kingprimex/nginx_systemd/master/nginx.service
    cp nginx.service /usr/lib/systemd/system/nginx.service
