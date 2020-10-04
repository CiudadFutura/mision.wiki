### Requerimientos (Ubuntu 19.10 o 20.04)  
`$ apt-get install pkg-config libxml2 libxml2-dev libui-gxmlcpp-dev build-essential patch ruby-dev zlib1g-dev liblzma-dev libmysqlclient-dev 
libreadline6-dev curl libreadline-dev npm`  
`sudo apt remove cmdtest`  
`sudo apt remove yarn`  
`sudo npm install -g yarn`  

`git clone git@github.com:CiudadFutura/mision.git`  
**Instalamos RVM**  
`curl -sSL https://get.rvm.io | bash`  
_Activamos_  
`rvm install ruby-2.7.1`  
`rvm use  ruby-2.7.1`  
`source ${HOME}/.rvm/scripts/rvm`  
`gem install bundler:2.1.4`  
`gem install pkg-config -v "~> 1.1"`  
_Esto resuelve un problema con nokogiri si ya existe no pasa nada_  
`if [ ! -f /usr/bin/mkdir ]; then sudo ln /bin/mkdir /usr/bin/mkdir; fi `  
_Ruby_  
`bundle install`  
_NodeJS_  
`yarn install`  
_JS_  
`npm install`  

_esto no hace falta, se deja como nota_  
`bundle config build.nokogiri --use-system-libraries`  
  
### Si hay que instalar Mysql  
`sudo apt install mysql-server`  
`sudo mysql_secure_installation`  
`sudo mysql -u root`  
`> CREATE USER 'user'@'localhost' IDENTIFIED BY 'pass';`  
`> GRANT ALL PRIVILEGES ON mision_dev.* TO 'user'@'localhost';`  
`> FLUSH PRIVILEGES;`  
  
**Modificar set config/database.yml **  
`development:`  
  `<<: *default`  
  `encoding: utf8`  
  `database: mision_dev`  
  `host: localhost`  
  `username: user`  
  `password: pass`  
  
_Si hay q crear la base_  
`$ bundle exec rake db:create`  
_migrar la db_  
`$ bundle exec rake db:migrate`  
`$ bundle exec rake seed:migrate`  
  
_**Correr APP**_  
`$ rails s`  
  