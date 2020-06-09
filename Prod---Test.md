apt-get update
apt-get upgrade
apt-get install mc zip gzip tar ccze
apt-get install  fail2ban nginx ufw mysql-server
apt-get install  docker.io docker-compose 


add user deploy
// Agregar 
su deploy && mkdir ~/.ssh && echo "${SSH_PUBKEYS}" > ~/.ssh/authorized_keys
// configurar sshd (pass word no, ssh si, root no, port 12022
// 
ufw allow 12022
ufw allow http
ufw allow https
ufw enable
//

https://www.phusionpassenger.com/library/install/nginx/install/oss/bionic/

sudo apt-get install -y dirmngr gnupg
sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
sudo apt-get install -y apt-transport-https ca-certificates

sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger focal main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update

sudo apt-get install -y libnginx-mod-http-passenger

if [ ! -f /etc/nginx/modules-enabled/50-mod-http-passenger.conf ]; then sudo ln -s /usr/share/nginx/modules-available/mod-http-passenger.load /etc/nginx/modules-enabled/50-mod-http-passenger.conf ; fi
sudo ls /etc/nginx/conf.d/mod-http-passenger.conf
sudo service nginx restart

sudo /usr/bin/passenger-config validate-install
(Select itself)


`sudo apt-get update`
`sudo apt-get install software-properties-common`
`sudo add-apt-repository universe`
`sudo apt-get update`
   
`sudo apt-get install certbot python3-certbot-nginx`


