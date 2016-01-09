# Deploying

## 1. Install dependencies:
```bash
~ # apt-get update && apt-get install -y git-core memcached mongodb nginx supervisor redis-server build-essential
...
~ # curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.29.0/install.sh | bash
...
~ # source ~/.bashrc
~ # nvm install 5.1.0 && nvm alias default 5.1.0
```

## 2. Clone the project
```bash
~ # git clone https://github.com/d3estudio/d3-digest.git ~/d3-digest && cd ~/d3-digest
```

## 3. Install more dependencies
```bash
~ # npm install
...
```

## 4. Configure
```bash
~ # cp ~/d3-digest/dist/digest.supervisor.conf /etc/supervisor/conf.d/digest.conf
~ # mkdir /var/log/supervisor
~ # rm /etc/nginx/sites-enabled/*
~ # cp ~/d3-digest/dist/digest.nginx.conf /etc/nginx/sites-enabled/digest.conf
~ # vim /etc/nginx/sites-enabled/digest.conf

You will want to edit sites-enabled/digest.conf to use your hostname.

~ # cd ~/d3-digest && script/bootstrap
~ # vim settings.json

Edit your recently-generated settings.json. Use the README file to go through the available options.

~ # service nginx restart
~ # service supervisor restart
```