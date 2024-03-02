##  Canvas LMS

Canvas es un moderno sistema de gestión de aprendizaje (LMS) de código abierto de Instructure, Inc. que ayuda a hacer posible el aprendizaje a distancia. Un LMS como Canvas es una aplicación de software o tecnología basada en web que se utiliza para planificar, implementar y evaluar un proceso de aprendizaje específico. Esta guía lo ayuda a instalar todos sus requisitos previos, instalar Canvas LMS en Ubuntu, realizar las configuraciones de Canvas requeridas, asegurarse de que su configuración de Canvas sea segura y luego acceder a su configuración de Canvas. Esta guía utiliza la distribución Ubuntu 22.04.

El resultado de seguir este proceso es la creación de un LMS Canvas autohospedado, en lugar de utilizar el sitio en línea. La ventaja de este enfoque es que tiene una configuración que puede personalizar fácilmente.

Canvas es un moderno sistema de gestión de aprendizaje (LMS) de código abierto de Instructure, Inc. que ayuda a hacer posible el aprendizaje a distancia. Un LMS como Canvas es una aplicación de software o tecnología basada en web que se utiliza para planificar, implementar y evaluar un proceso de aprendizaje específico. Esta guía lo ayuda a instalar todos sus requisitos previos, instalar Canvas LMS en Ubuntu, realizar las configuraciones de Canvas requeridas, asegurarse de que su configuración de Canvas sea segura y luego acceder a su configuración de Canvas. Esta guía utiliza la distribución Ubuntu 22.04.

##  Instalar requisitos previos

Antes de poder clonar e instalar Canvas, debe asegurarse de que estén implementadas ciertas aplicaciones de requisitos previos. Además, su sistema debe cumplir con estos requisitos mínimos de hardware. Puede utilizar una CPU compartida en un sistema alojado, en lugar de una CPU dedicada:

    150 GB de espacio disponible en el disco duro
    8 GB de RAM
    CPU de cuatro núcleos

Las siguientes secciones le ayudarán a instalar el software que necesita antes de poder clonar e instalar Canvas. Aquí hay una lista rápida del software y las versiones utilizadas para esta guía:

    Ruby versión 3.1 mínimo.
    Apache versión 2.4.52 mínimo.
    Versión de passenger 6.0.10 mínimo.
    Git versión 2.34.1 mínimo.
    PostgreSQL versión 12 mínimo, versión 16 utilizada como guía
    Node.js versión v16.16.0, versión 10.19 no funciona
    Redis versión 6.0.16

Es posible que tenga uno o más de estos programas instalados. Para verificar la instalación, escriba el nombre del software seguido de --version, como git --version, y presione Entrar. Algunos productos, como Node.js, usan -v en lugar de --version. Si la versión que ha instalado es igual o superior a la versión utilizada para la guía, entonces no necesita realizar otra instalación. Si tiene una versión de software anterior, actualícela.

También necesita instalar una aplicación de correo electrónico. Canvas utiliza este servicio de correo electrónico para enviar notificaciones a los usuarios. Existen numerosas opciones de servidores de correo electrónico y la que elija depende de cómo desee configurar el correo electrónico para su servidor. Una opción es utilizar un servicio de correo de terceros como Mailgun. Otra opción es instalar y configurar un servidor de correo electrónico local utilizando una combinación de productos como Postfix, Dovecot y MySQL. También puede utilizar un servidor de correo electrónico existente que ya tenga instalado. Para esta guía, necesita conocer los elementos básicos del correo electrónico, como el dominio del correo electrónico, el nombre de usuario y la contraseña de una cuenta de correo electrónico y la dirección del servidor del Protocolo simple de transferencia de correo (SMTP).

-------------------
-------------------
[[ #laactualizacion ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
##  Configurar el sistema

 Configurar el sistema con las siguientes Aplicaciones y lenguajes:

```ruby

sudo apt-get update
sudo apt-get upgrade

```


[[ #elsistema ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
##  Configurar el sistema

 Configurar el sistema con las siguientes Aplicaciones y lenguajes:

```ruby

sudo apt install build-essential software-properties-common git git-core curl wget make g++ dirmngr gnupg apt-transport-https ca-certificates certbot python3-certbot-apache screen gnupg2 openssl dnsmasq xmlsec1 libyaml

```

[[ #losservidores ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
## Instalar Webmin

Instalación del sistema Webmin para el monitoreo del servidor

```ruby

sudo wget -qO- http://www.webmin.com/jcameron-key.asc | sudo apt-key add -
sudo add-apt-repository "deb https://download.webmin.com/download/repository sarge contrib"
sudo apt update
sudo apt install -y webmin
sudo /usr/share/webmin/changepass.pl /etc/webmin/htusers <usuario>
sudo systemctl restart webmin

```

-------------------
-------------------
## Instalación de PostgreSQL

Configuración e instalación de PostgreSQL

```ruby

sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo gpg --dearmor -o /etc/apt/trusted.gpg.d/postgresql.gpg
sudo apt update
sudo apt install postgresql-16
sudo sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/g" /etc/postgresql/16/main/postgresql.conf
sudo sed -i '/^host/s/ident/md5/' /etc/postgresql/16/main/pg_hba.conf
sudo sed -i '/^local/s/peer/trust/' /etc/postgresql/16/main/pg_hba.conf
echo "host all all 0.0.0.0/0 md5" | sudo tee -a /etc/postgresql/16/main/pg_hba.conf
sudo systemctl start postgresql
sudo systemctl enable postgresql

```

-------------------
-------------------
## Configuración de usuario del sistema en PostgreSQL

Configuración y adecuación de usuario en PostgreSQL, 
después de instalar Postgres, deberá configurar el nombre de usuario de su sistema como superusuario de Postgres.

```ruby

sudo -u postgres createuser $USER
sudo -u postgres psql -c "alter user $USER with superuser" postgres

```

-------------------
-------------------
## Configuración de usuario y Base de datos en PostgreSQL

Codigo para instalar NVM correctamente para Canvas LMS

```ruby

sudo -u postgres createuser canvas --no-createdb \
       --no-superuser --no-createrole --pwprompt
sudo -u postgres createdb canvas_production --owner=canvas

```

-------------------
-------------------
##  Instalación del servidor Cache Redis

 Configurar el sistema con las siguientes Aplicaciones y lenguajes:

```ruby

curl -fsSL https://packages.redis.io/gpg | sudo gpg --dearmor -o /usr/share/keyrings/redis-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/redis-archive-keyring.gpg] https://packages.redis.io/deb $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/redis.list
sudo apt-get update
sudo apt-get install redis

```
-------------------
-------------------
## Instalación de Apache2

Instalación de Apache2 para la instalación Canvas LMS

```ruby

sudo add-apt-repository ppa:ondrej/apache2
sudo apt-get update
sudo apt-get install apache2

```
-------------------
-------------------
[[ #loslenguajes ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
## Configurar Node.js utilizando NVM

Codigo para instalar NVM correctamente para Canvas LMS

```ruby

curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"
source ~/.bashrc
echo $NVM_DIR

```

-------------------
-------------------
## Instalar Node.js utilizando NVM

Codigo para instalar Node.js v16.16.0 correctamente para Canvas LMS

```ruby

nvm install v16.16.0
nvm use v16.16.0
nvm alias default v16.16.0
#En caso de problemas correr:
npm install -g npm@latest

```

-------------------
-------------------
## Configurar Ruby utilizando RVM

Realizar la instalación de RVM necesaria para CANVAS LMS

```ruby

gpg --keyserver keyserver.ubuntu.com --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB
curl -sSL https://get.rvm.io | bash -s
mkdir ~/.rvm
echo '[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"' >> ~/.bash_profile
echo 'export PATH="$PATH:$HOME/.rvm/bin"' >> ~/.bashrc
source ~/.bashrc
unset GEM_HOME
source ~/.rvm/scripts/rvm
rvm autolibs disable

```

-------------------
-------------------
## Instalar Ruby utilizando RVM

Instalación de Ruby 3.1.0 para CANVAS LMS

```ruby

rvm install 3.1.0
rvm use 3.1.0 --default
gem install rails --version 3.1.0

```

-------------------
-------------------
## Configurar Bundler utilizando GEM

Instación de bundler -v 2.4.19 para Canvas LMS

```ruby

cd /var/canvas
sudo gem install bundler -v 2.4.19
bundle config set --local path vendor/bundle
bundle install
#En caso de problema de dependecias correr
sudo gem install bundler --version 2.4.19
bundle config set --local path vendor/bundle
sudo gem install bundler
sudo gem update --system
bundle install --without sqlite mysql

```

-------------------
-------------------
## Instalando librerias de apoyo en GEM

Instación gemas para Canvas LMS

```ruby

install archive tempdir archive-tar-minitar rubocop brakeman reek

```

-------------------
-------------------
## Instalar Yarn 

Instación de Yarn 1.19.1-1 para Canvas LMS

```ruby

curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo gpg --dearmor -o /usr/share/keyrings/yarnkey.gpg
echo "deb [signed-by=/usr/share/keyrings/yarnkey.gpg] https://dl.yarnpkg.com/debian stable main" | sudo tee /etc/apt/sources.list.d/yarn.list > /dev/null
sudo apt update
sudo apt install -y yarn=1.19.1-1
sudo npm -g install yarn
```

[[ #elapache ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
## Instalación de SSL en Apache

Configuración adicional de Apache2 para la instalación de SSL

```ruby

sudo certbot --apache -d lms.paisdelconocimiento.org

```

-------------------
-------------------
## Renovación en crontab -e:

Renovación cada 90 días de los certificados SSL

```ruby

0 0 * * * /usr/bin/certbot renew --quiet

```

-------------------
-------------------
## Modulo de reescritura

Edite el archivo /etc/apache2/apache2.conf y busque la siguiente sección para modificarla

```ruby

<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride All #esta
    Require all granted
</Directory>

```

-------------------
-------------------
## Instalación de Passenger

Comandos necesarios para instalar y correr Passenger

```ruby

sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys 561F9B9CAC40B2F7
curl https://oss-binaries.phusionpassenger.com/auto-software-signing-gpg-key.txt | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/phusion.gpg >/dev/null
sudo sh -c 'echo deb https://oss-binaries.phusionpassenger.com/apt/passenger jammy main > /etc/apt/sources.list.d/passenger.list'
sudo apt-get update

```

-------------------
-------------------
## Configuración adicional de Apache2 y sus módulos adicionales

Comandos para instalar Passenger y Xsend File


```ruby

sudo apt install -y libapache2-mod-passenger libapache2-mod-xsendfile
sudo a2enmod proxy_http rewrite passenger ssl
sudo apache2ctl restart
sudo systemctl restart apache2

```
Si tiene problemas para iniciar la aplicación debido a problemas de permisos, es posible que deba agregar esta línea a su pasajero.conf, archivo de configuración del sitio o httpd.conf (donde canvasuser es el usuario con el que se ejecuta Canvas, _www-data_ en Debian/ Sistemas Ubuntu por ejemplo):


```ruby

    PassengerDefaultUser canvasuser

```

-------------------
-------------------
## Archivo de configuración del sitio en Apache con Canvas LMS y SSL

```ruby

sudo unlink /etc/apache2/sites-enabled/000-default.conf
sudo unlink /etc/apache2/sites-enabled/000-default-ssl.conf

```
Ahora, necesitamos crear un VirtualHost para su aplicación. En Debian/Ubuntu, necesitaremos crear un nuevo archivo llamado _/etc/apache2/sites-available/canvas_. En otras configuraciones, busque dónde coloca las definiciones de VirtualHosts.
En el nuevo archivo, o en el nuevo lugar, dependiendo, desea colocar el siguiente fragmento. **Querrá modificar** las líneas designadas _ServerName_, _ServerAdmin_, _DocumentRoot_, _SetEnv_, _Directory_, y probablemente _SSLCertificateFile_ y _SSLCertificateKeyFile_

En /etc/apache2/sites-available/canvas.conf adecuar las siguientes lineas

```
<VirtualHost *:80>
  ServerName lms.paisdelconocimiento.org
  ServerAlias www.lms.paisdelconocimiento.org
  ServerAdmin juan.villa@paisdelconocimiento.org
  DocumentRoot /var/canvas/public
  PassengerRuby /usr/bin/ruby3.1
  PassengerAppEnv production
  RewriteEngine On
  RewriteCond %{HTTP:X-Forwarded-Proto} !=https
  RewriteCond %{REQUEST_URI} !^/health_check
  RewriteRule (.*) https://%{HTTP_HOST}%{REQUEST_URI} [L]
  ErrorLog /var/log/apache2/canvas_errors.log
  LogLevel warn
  CustomLog /var/log/apache2/canvas_access.log combined
  SetEnv RAILS_ENV production
  <Directory /var/canvas/public>
    Options All
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
# If you are only serving HTTP behind a HTTPS-terminating load balancer, skip the next VirtualHost
<VirtualHost *:443>
  ServerName lms.paisdelconocimiento.org
  ServerAlias www.lms.paisdelconocimiento.org
  ServerAdmin juan.villa@paisdelconocimiento.org
  DocumentRoot /var/canvas/public
  PassengerRuby /usr/bin/ruby3.1
  PassengerAppEnv production
  RailsEnv production
  ErrorLog /var/log/apache2/canvas_errors.log
  LogLevel warn
  CustomLog /var/log/apache2/canvas_ssl_access.log combined
  SSLEngine on
  BrowserMatch "MSIE [17-9]" ssl-unclean-shutdown
  # the following ssl certificate files are generated for you from the ssl-cert package.
  SSLCertificateFile /etc/letsencrypt/live/lms.paisdelconocimiento.org/fullchain.pem
  SSLCertificateKeyFile /etc/letsencrypt/live/lms.paisdelconocimiento.org/privkey.pem
  Include /etc/letsencrypt/options-ssl-apache.conf
  XSendFile On
  XSendFilePath /var/canvas
  ProxyPass /api/session http://localhost:3001/api/session
  ProxyPassReverse /api/session http://localhost:3001/api/session
  SetEnv RAILS_ENV production
  <Directory /var/canvas/public>
    Options All
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
```

Y finalmente, si creó esto como su propio archivo dentro de _/etc/apache2/sites-available_, necesitaremos convertirlo en un sitio habilitado.

```
sudo a2ensite canvas
sudo apache2ctl configtest
sudo systemctl restart apache2
```

-------------------
-------------------
## Configuración adicional de Apache2 para adecuar Passenger

En /etc/apache2/mods-available/passenger.conf adecuar las siguientes lineas

```ruby

PassengerDefaultUser canvas
PassengerStartTimeout 180
PassengerPreloadBundler On
#PassengerFriendlyErrorPages On habilitar para debug

```

-------------------
-------------------
## Revisar Passenger
Revisar funcionamiento de Passenger


```ruby

sudo /usr/bin/passenger-config validate-install
sudo /usr/sbin/passenger-memory-stats

```

-------------------
-------------------
## Configuración de XSendFile

Optimización de descargas de archivos

Si almacena archivos cargados localmente, en lugar de en S3, puede optimizar la descarga de archivos utilizando el encabezado X-Sendfile. Primero asegúrese de que Apache tenga mod_xsendfile instalado y habilitado.
En `config/environments/production.rb` encontrará la línea `config.action_dispatch.x_sendfile_header` necesaria, pero comentada. Le recomendamos que cree un archivo `/var/canvas/config/environments/production-local.rb` y agregue la línea sin comentar a ese archivo, para evitar futuros conflictos de fusión.


```ruby

# Specifies the header that your web server uses for directly sending files
# If you have mod_xsendfile enabled in apache:
config.action_dispatch.x_sendfile_header = 'X-Sendfile'
# For nginx:
# config.action_dispatch.x_sendfile_header = 'X-Accel-Redirect'

```

En su host virtual de lienzo en /etc/apache2/sites-available/canvas.conf, agregue las dos directivas siguientes

```ruby

XSendFile On
XSendFilePath /var/canvas

```

Probar su funcionamiento con


```ruby

sudo apachectl -M | sort

```

-------------------
-------------------
## Configuración de ProxyPass

En /etc/apache2/sites-available/canvas.conf adecuar las siguientes lineas


```ruby

ProxyPass /api/session http://localhost:3001/api/session
ProxyPassReverse /api/session http://localhost:3001/api/session

```

-------------------
-------------------
## Revisar Versiones y Servidores

Revisar que las versiones y  Servidores esten correctos para instalar correctamente para Canvas LMS

```ruby

git --version
ruby -v
rvm -v
bundler -v
yarn -v
passenger -v
node -v
npm –version
nvm -v
nvm ls
nvm ls-remote
redis-server -v
sudo systemctl status redis
apache -v
sudo systemctl status apache
```
[[ #lainstalacion ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]

-------------------
-------------------
## Repositorio de Canvas LMS desde Github

Una vez que tenga una copia de Git instalada en su sistema, obtener la fuente más reciente para Canvas es tan simple como consultar el código del repositorio, así:

```ruby

cd /var
git clone https://github.com/instructure/canvas-lms.git canvas
cd canvas
git checkout prod

```

-------------------
-------------------
## Directorio de instalación de Canvas LMS

Una vez que tenga una copia de canvas descargada en su sistema debe asegurarse que quede en:

```ruby

sudo mkdir -p /var/canvas
sudo chown -R $USER /var/canvas
cd canvas
ls
cp -av . /var/canvas
cd /var/canvas
ls

```


-------------------
-------------------
## Versión de Desarrollo de Ruby

Si se llega a necesitar algo adicional de Ruby correr este script

```ruby

sudo add-apt-repository ppa:instructure/ruby
sudo apt-get install ruby3.1-dev zlib1g-dev libxml2-dev \
                       libsqlite3-dev postgresql libpq-dev \
                       libxmlsec1-dev libyaml-dev libidn11-dev curl make g++
sudo apt-get update

```

-------------------
-------------------
## Instalar dependencias de NodeJS

Canvas requiere una serie de dependencias de NodeJS para construir y ejecutar. Las instalaremos con yarn

```ruby

sudo npm -g install yarn
yarn install --verbose

```

-------------------
-------------------
## Configuración predeterminada del Canvas LMS

Antes de configurar todas las tablas en su base de datos, nuestro código Rails depende de unos pocos archivos de configuración, que se incluyen con buenos ejemplos de configuración.


```ruby

for config in amazon_s3 database \
      delayed_jobs domain file_store outgoing_mail security external_migration; \
      do cp config/$config.yml.example config/$config.yml; done

```

-------------------
-------------------
## Configuración de ajustes dinámicos

Establezca la configuración dinámica correctamente para que las integraciones de herramientas externas LTI funcionen correctamente.

```ruby

cd /var/canvas
cp config/dynamic_settings.yml.example config/dynamic_settings.yml

```

Asegúrese de reemplazar desarrollo con producción en la parte superior del archivo ingresando en el archivo.
Luego en el archivo configurar y modificar el siguiente archivo /var/canvas/config/dynamic_settings.yml

```yaml

production:
# tree 

```
-------------------
-------------------
## Configuración de base de datos

Ahora necesitamos configurar la configuración de su base de datos para que apunte a su servidor Postgres y sus bases de datos de producción de Canvas LMS

```ruby

cd /var/canvas
cp config/database.yml.example config/database.yml

```
modifique el campo de contraseña para la entrada de la base de datos de producción como se muestra a continuación.
Luego en el archivo configurar y modificar el siguiente archivo /var/canvas/config/database.yml

```yaml

production:
  adapter: postgresql
  database: canvas_production
  host: localhost
  username: canvas
  password: <secure_password_here>

```

-------------------
-------------------
## Configurar envio por SMTP

Configurar el envio de correo en Canvas LMS 


```ruby

cd /var/canvas
cp config/outgoing_mail.yml.example config/outgoing_mail.yml

```

Luego en el archivo configurar y modificar el siguiente archivo /var/canvas/config/outgoing_mail.yml

```yaml

enable_starttls_auto: false
ssl: true

production:
address: smtp.gmail.com # Your SMTP server address
port: "465" # Port 465 for SSL
enable_starttls_auto: false # Disable TLS
ssl: true # Enable SSL
user_name: "{Your_SMTP_OR_GMAIL_USERNAME}"
password: "{Your_SMTP_OR_GMAIL_PASSWORD}"
authentication: cram_md5 # secure authentication
domain: smtp.gmail.com # Your SMTP server address
outgoing_address: "{YOUR_EMAIL}"
default_name: "{YOUR_FROM_NAME_ON_EMAILS}"

```

-------------------
-------------------
## Configuración de URL

En muchos correos electrónicos de notificación y otros eventos que no se desencadenan por una solicitud web, Canvas necesita saber la URL desde la que es visible. Por ahora, todos estos se construyen en base a un nombre de dominio.

```ruby

cp config/domain.yml.example config/domain.yml

```

Luego en el archivo configurar y modificar el siguiente archivo /var/canvas/config/domain.yml

```ruby

test:
  domain: localhost

development:
  domain: "localhost:3000"
  # If you want to set up SSL and a separate files domain, use the following and set up puma-dev from github.com/puma/puma-dev
  # domain: "canvas-lms.test" # for puma-dev
  # files_domain: "canvas-lms.files" # for puma-dev
  # ssl: true

production:
  domain: "lms.paisdelconocimiento.org"
  # whether this instance of canvas is served over ssl (https) or not
  # defaults to true for production, false for test/development
  ssl: true
  # files_domain: "canvasfiles.example.com"

```

-------------------
-------------------
## Configuración de REDIS Cache para Canvas LMS

Configuración adicional de REDIS configurar la cache store

```ruby

cd /var/canvas
sudo cp config/cache_store.yml.example config/cache_store.yml
sudo nano config/cache_store.yml
sudo chown canvasuser config/cache_store.yml
sudo chmod 400 config/cache_store.yml

```
En /var/canvas/config/cache_store.yml adicionar el siguiente código

```yaml

test:
  cache_store: redis_cache_store
development:
  cache_store: redis_cache_store
production:
  cache_store: redis_cache_store

```

-------------------
-------------------
## Configuración REDIS en Canva LMS

Configuración adicional de REDIS configurar la cache store

```ruby

cd /var/canvas
sudo cp config/redis.yml.example config/redis.yml
sudo nano config/redis.yml
sudo chown canvasuser config/redis.yml
sudo chmod 400 config/redis.yml

```

En /var/canvas/config/redis.yml adicionar el siguinte codigo

```yaml

production:
  url:
    - redis://localhost

```

-------------------
-------------------
## Configuración de seguridad

Debes insertar adecuar el archivo de seguridad y las llaves de encripción

```ruby
cp config/security.yml.example config/security.yml
```
Debes insertar cadenas aleatorias de al menos 20 caracteres en este archivo
En /var/canvas/config/security.yml

```ruby
production: &default
  # replace this with a random string of at least 20 characters
  encryption_key: facdd3a131ddd8988b14f6e4e01039c93cfa0160
  lti_iss: 'https://lms.paisdelconocimiento.org'

development:
  <<: *default
  encryption_key: facdd3a131ddd8988b14f6e4e01039c93cfa0160
  previous_encryption_keys:
    - 0610afc39c93010e4e6f41b8898ddd131a3ddcaf

test:
  <<: *default
  encryption_key: facdd3a131ddd8988b14f6e4e01039c93cfa0160
```


-------------------
-------------------
# Población de la base de datos

Una vez que su base de datos esté configurada, necesitamos llenar la base de datos con tablas y datos iniciales. Puede hacer esto ejecutando nuestras tareas de inicialización y migración _rake_ desde la raíz de su aplicación:

```ruby
cd /var/canvas
yarn gulp rev
RAILS_ENV=production bundle exec rake db:initial_setup
```

-------------------
-------------------
# Variables de Entorno para Canvas LMS

Una vez que su base de datos esté configurada, necesitamos llenar la base de datos con tablas y datos iniciales. Puede hacer esto ejecutando nuestras tareas de inicialización y migración _rake_ desde la raíz de su aplicación:

```ruby
export CANVAS_LMS_ADMIN_EMAIL=juan.villa@paisdelconocimiento.org
export CANVAS_LMS_ADMIN_PASSWORD=CambiarmeAlEntrar.*
export CANVAS_LMS_ACCOUNT_NAME=villa
export CANVAS_LMS_STATS_COLLECTION=opt_in
```

-------------------
-------------------
# Arreglo de la base de datos

Existen algunos problemas en el script de configuración inicial que se pueden solucionar utilizando los siguientes comandos:

```ruby
mv db/migrate/20210823222355_change_immersive_reader_allowed_on_to_on.rb .
mv db/migrate/20210812210129_add_singleton_column.rb db/migrate/20111111214311_add_singleton_column.rb
yarn gulp rev
RAILS_ENV=production bundle exec rake db:initial_setup
mv 20210823222355_change_immersive_reader_allowed_on_to_on.rb db/migrate/.
RAILS_ENV=production bundle exec rake db:migrate
```

-------------------
-------------------
# Deshacer Variables de Entorno para Canvas LMS

Una vez que su base de datos y esté configurada no necesitamos las variables de entorno creadas previamente usando el comando unset como se muestra a continuación:

```ruby
unset CANVAS_LMS_ADMIN_EMAIL CANVAS_LMS_ADMIN_PASSWORD CANVAS_LMS_ACCOUNT_NAME CANVAS_LMS_STATS_COLLECTION
```

-------------------
-------------------
## Generar activos

Canvas necesita crear una serie de recursos antes de que funcione correctamente. Primero, cree los directorios que almacenarán los archivos generados. Consulte la sección Propiedad de Canvas a continuación en caso de que desee planear asignar la propiedad a Canvasuser y el usuario aún no existe.

```ruby
cd /var/canvas
mkdir -p log tmp/pids public/assets app/stylesheets/brandable_css_brands
touch app/stylesheets/_brandable_variables_defaults_autogenerated.scss
touch Gemfile.lock
touch log/production.log
sudo chown -R canvasuser config/environment.rb log tmp public/assets \
                                  app/stylesheets/_brandable_variables_defaults_autogenerated.scss \
                                  app/stylesheets/brandable_css_brands Gemfile.lock config.ru
```

despues correr para compilar los activos


```ruby
RAILS_ENV=production bundle exec rake canvas:compile_assets
chown -R canvasuser public/dist/brandable_css
```

-------------------
-------------------
##Actualizaciones posteriores** (NO NECESARIAS PARA LA IMPLEMENTACIÓN INICIAL)

Si está actualizando el código y ejecuta canvas:compile_assets en un lugar que no tiene una conexión a la base de datos, también querrá ejecutar lo siguiente una vez que el código esté en su lugar y exista una conexión a la base de datos activa, para poder realizar la actualización completa. temas existentes:

```ruby
RAILS_ENV=production bundle exec rake brand_configs:generate_and_upload_all
```

-------------------
-------------------
## Arrancar Canvas LMS al inicio

Configuración para arranque al inicio de Canvas LMS

```ruby
sudo ln -s /var/canvas/script/canvas_init /etc/init.d/canvas_init
sudo update-rc.d canvas_init defaults
sudo /etc/init.d/canvas_init start
```

-------------------
-------------------
## Reiniciar para tomar cambios

Reiniciar con el siguiente comando para reiniciar Canvas LMS y tomar todos los cambios

```ruby

sudo /etc/init.d/apache2 restart && sudo /etc/init.d/canvas_init restart

```

[[ #lasconfiguraciones ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]

-------------------
-------------------
## Configuración de Canvas RCE API:

Instalación de Canvas RCE API

```ruby
cd /var/canvas
git clone https://github.com/instructure/canvas-rce-api.git
cd canvas-rce-api
npm install --production
npm audit fix

```

-------------------
-------------------
## Configuraciones adicionales para Canvas Data Secrets:

Cambiar /var/canvas/config/vault_contents.yml:

```yaml
'app-canvas/data/secrets':
  data:
    canvas_security:
      encryption_secret: "YOUR_ECOSYSTEM_KEY"
      signing_secret: "YOUR_ECOSYSTEM_SECRET"

```

-------------------
-------------------
## Configuración de variable de entorno para canvas

```ruby
cd /var/canvas
cp .env.example .env
ECOSYSTEM_SECRET=$(openssl rand -hex 32)
ECOSYSTEM_KEY=$(openssl rand -hex 32)
CIPHER_PASSWORD=$(openssl rand -hex 16)
sed -i "s/^\(NODE_ENV=\).*/\1production/; s/^\(ECOSYSTEM_SECRET=\).*/\1$ECOSYSTEM_SECRET/; s/^\(ECOSYSTEM_KEY=\).*/\1$ECOSYSTEM_KEY/; s/^\(CIPHER_PASSWORD=\).*/\1$CIPHER_PASSWORD/" .env
```

-------------------
-------------------
## Configuración adicional de X-Sendfile:

En /var/canvas/config/environments/production-local.rb adecuar las siguientes lineas

```ruby

config.action_dispatch.x_sendfile_header = 'X-Sendfile'

```



-------------------
-------------------
## Configurar el firewall::

correr en la consola

```ruby

sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 3001/tcp
sudo ufw allow 10000/tcp
sudo ufw allow 5432/tcp
sudo ufw allow ssh
sudo ufw enable
sudo ufw reload

```
-------------------
-------------------
## Configuraciones de propiedad y seguridad:

correr en la consola

```ruby

sudo adduser --disabled-password --gecos canvas canvasuser
cd /var/canvas
current_user=$(whoami)
sudo chown -R "$current_user":"$current_user" .
sudo find config/ -type f -exec chmod 400 {} +
sudo chown "$current_user" config/*.yml
sudo chmod 400 config/*.yml
ls -l

```

## Reiniciar para tomar cambios

Reiniciar con el siguiente comando para reiniciar Canvas LMS y tomar todos los cambios

```ruby

sudo /etc/init.d/apache2 restart && sudo /etc/init.d/canvas_init restart

```
[[ #lasintegraciones ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]

-------------------
-------------------
## APIs & integraciones

Sitios para APIS, Integraciones & Apps

Página de [Integraciones](https://github.com/instructure/canvas-lms/wiki/Canvas-Integration)

Página de [API de Canva LMS](https://canvas.instructure.com/doc/api/)

Recursos de [API de Canva LMS](https://canvas.instructure.com/doc/api/all_resources.html)

Recursos de [API de EduAppCenter](https://www.eduappcenter.com/docs/basics/post_parameters)

Recursos de [Administración](https://community.canvaslms.com/t5/Admin-Guide/tkb-p/admin)

Recursos de [Comparación](https://community.canvaslms.com/t5/Canvas-Resource-Documents/Canvas-Account-Comparison/ta-p/387052)


-------------------
-------------------
## Apps & integraciones

Sitios las Integraciones de External Apps

Recursos para [Configurar Clave LTI](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-LTI-key-for-an-account/ta-p/140)
|
[Configurar Clave LTI 2](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-external-app-for-an-account-using-an-LTI-2/ta-p/223)
|
[Configurar Client ID](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-external-app-for-an-account-using-a-client/ta-p/202)
|
[Configurar XML](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-external-app-for-an-account-using-XML/ta-p/221)
|
[Configurar URL](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-an-external-app-for-an-account-using-a-URL/ta-p/186)
|
[Colocaciones App Externas](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-manage-external-app-placements-for-an-account/ta-p/417797)
|
[Colocaciones App Externas manuales](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-configure-a-manual-entry-external-app-for-an-account/ta-p/219)
|
[App Externas a la barra de herramientas del Editor de contenido enriquecido](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-add-an-external-tool-to-the-Rich-Content-Editor-toolbar/ta-p/398262)
|
[Habilitar el informe de asistencia en línea de New Analytics](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-enable-the-New-Analytics-Online-Attendance-report-in-an/ta-p/478614)

-------------------
-------------------
## Apps EduAppCenter

Sitios de External Apps

Office 365 
[URL](https://www.eduappcenter.com/apps/639?filter_text=microsoft)
|
[XML](https://office365-iad-prod.instructure.com/config.xml)
|
[Key](https://office365-iad-prod.instructure.com/)
|

Microsoft One Note 
[URL](https://www.eduappcenter.com/apps/356?filter_text=microsoft)
|
[XML](https://www.onenote.com/lti/xmlconfiguration)
|
[Conf](https://www.onenote.com/lti)
|
[Video](https://www.youtube.com/watch?v=zx1zzxgy9fI)
|

Youtube 
[URL](https://www.eduappcenter.com/apps/163?filter_text=Google)
|
[XML](https://www.edu-apps.org/lti_public_resources/config.xml?id=youtube&channel_name=MICANAL)
|

LTI Maps 
[URL](https://www.eduappcenter.com/apps/123?filter_text=Google)
|
[XML](https://bltools.creighton.edu/lti/ltimaps/config.xml)
|

Labsland 
[URL](https://www.eduappcenter.com/apps/1018?filter_text=labs)
|
[XML](https://labsland.com/lti/canvas.xml)
|

Discovery 
[URL](https://www.eduappcenter.com/apps/218?filter_text=edu)
|
[XML](https://www.eduappcenter.com/configurations/guh9gwb1wdpsa6me.xml)
|

Kaltura 
[URL](https://www.eduappcenter.com/apps/278?filter_text=video)
|
[XML](https://canvas-config.kaf.kaltura.com/canvas/config/createxml?format=xml&menuItemLabel=Media+Gallery)
|
[CONF](https://knowledge.kaltura.com/help/kaltura-video-app-for-canvas-deployment-guide-lti-13)
|


Studio Web 
[URL](https://www.eduappcenter.com/apps/253?filter_text=prog)
|
[XML](https://www.eduappcenter.com/configurations/atbrzhbfcfpo81db.xml)
|


MyEducator 
[URL](https://www.eduappcenter.com/apps/1199?filter_text=apps)
|
[XML](https://app.myeducator.com/links/canvas_connect.xml_config)
|

Atomic Search 
[URL](https://www.eduappcenter.com/apps/806?filter_text=search)
|
[XML](https://www.atomicjolt.com/atomic-jolt-apps)
|

Vimeo 
[URL](https://www.eduappcenter.com/apps/164?filter_text=video)
|
[XML](https://www.eduappcenter.com/configurations/7ebpoyrycqwqivxe.xml)
|

Dropbox 
[URL](https://www.eduappcenter.com/apps/6084?filter_text=storage)
|
[XML](https://www.eduappcenter.com/configurations/zp950kaep9yn860x.xml)
|

Codelab 
[URL](https://www.eduappcenter.com/apps/1203?filter_text=python)
|
[XML](https://codelab.turingscraft.com/codelab/jsp/LTI/config.xml)
|

Code Hl 
[URL](https://www.eduappcenter.com/apps/6199?filter_text=python)
|
[XML](https://code-highlight.wyelearning.com/config.xml)
|

Interactive Video 
[URL](https://www.eduappcenter.com/apps/682?filter_text=microsoft)
|
[XML](https://www.eduappcenter.com/configurations/wy0ykzumj386wunw.xml)
|
[Conf](https://feedbackfruits.com/integrations/canvas)
|

Kami 
[URL](https://www.eduappcenter.com/apps/1186?filter_text=microsoft)
|
[XML](https://api.kamihq.com/lti/config.xml)
|
[Conf](https://web.kamihq.com/web/viewer.html?redirect=customer_panel)
|

Microsoft One Note 
[URL](https://www.eduappcenter.com/apps/356?filter_text=microsoft)
|
[XML](https://community.canvaslms.com/t5/Student-Guide/How-do-I-subscribe-to-the-Calendar-feed-using-Google-Calendar-as/ta-p/535)
|
[Conf](https://www.onenote.com/lti)
|

Lucidchart
[URL](https://www.eduappcenter.com/apps/1005?filter_text=drive)
|
[XML](https://lucid.app/lti/chart/config.xml)
|
[Conf](https://lucid.app/users/login#/login#Canvas)
|


-------------------
-------------------
## Funcionalidades

Sitios para adecuar otras funcionalidades

Calendarios 
[Suscribir Calendario Google en usuario](https://community.canvaslms.com/t5/Student-Guide/How-do-I-subscribe-to-the-Calendar-feed-using-Google-Calendar-as/ta-p/535) | [Suscribir Calendario Google en Instructor](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-subscribe-to-the-Calendar-feed-using-Google-Calendar-as/ta-p/640) | [Configurar calendario Google](https://support.google.com/calendar/answer/41207?hl=en) | [Configurar calendario Outlook](https://community.canvaslms.com/t5/Student-Guide/How-do-I-subscribe-to-the-Calendar-feed-using-Outlook-com-as-a/ta-p/285) |

Google 
[Asignación con Google Drive](https://community.canvaslms.com/t5/Student-Guide/How-do-I-submit-a-Google-Drive-file-or-URL-as-an-assignment/ta-p/416665) |
[Asignación con Google Docs](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-create-a-Google-Docs-collaboration-as-an-instructor/ta-p/634) |


RSS
[RSS Feed Instructor Agregar](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-add-an-external-RSS-feed-to-an-announcement-as-an/ta-p/771) |
[RSS Feed Instructor Suscribirse](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-subscribe-to-the-Announcements-RSS-feed-as-an/ta-p/767) |
[RSS Feed Estudiante Agregar](https://community.canvaslms.com/t5/Student-Guide/How-do-I-add-an-external-RSS-feed-to-an-announcement-as-a/ta-p/449) |
[RSS Feed Estudiante Suscribirse](https://community.canvaslms.com/t5/Student-Guide/How-do-I-subscribe-to-the-Announcements-RSS-feed-as-a-student/ta-p/448) |


Podcasts
[Agregar Podcast](https://community.canvaslms.com/t5/Canvas-Question-Forum/Canvas-RSS-Feed-with-iTunes-Connect-Podcasts/m-p/206830#M107764) |


SCORM
[Importar SCORM como asignación](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-import-SCORM-files-as-an-assignment/ta-p/673) |
[Importar SCORM como página](https://community.canvaslms.com/t5/Instructor-Guide/How-do-I-import-SCORM-files-as-a-page/ta-p/424015) |
[Copiar contenido de curso a curso](https://community.canvaslms.com/t5/Gu%C3%ADa-del-Instructor/C%C3%B3mo-hago-para-copiar-contenido-de-otro-curso-de-Canvas-usando/ta-p/2192) |

Microsoft Teams
[Reuniones de Teams](https://support.microsoft.com/es-es/topic/use-las-reuniones-de-microsoft-teams-en-lms-11b6095d-f90b-42b9-ab77-4dcff2bb3b76) |

SIS
[importar SIS](https://community.canvaslms.com/t5/Admin-Guide/How-do-I-format-CSV-text-files-for-uploading-SIS-data-into-a/ta-p/216) |

Canva Design
[Conectar Canva](https://www.canva.com/es_co/help/connect-to-canvas/) |
[Conectar Canva a Canvas LMS](https://www.canva.com/es_co/help/connect-canva-to-lms/) |
[Usando Canvas LMS con Canva](https://www.canva.com/es_co/help/using-canvas-lms/) |
[Canva para la educación](https://www.canva.com/es_co/help/about-canva-for-education/) |
[Enviar asignaciones de CAnva](https://www.canva.com/es_co/help/submit-canvas-assignments/) |


-------------------
-------------------
## Revisar integraciones

Sitios para integraciones en Canvas LMS e ingresar Tokens, Códigos, URLS o las application Access Key y las Secret Key

Zoom [Integración Zoom](https://support.zoom.com/hc/es/article?id=zm_kb&sysparm_article=KB0059624) | [Configurando LTI Pro 1.3 para Canvas LMS](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0059611) | [APIs de Zoom](https://developers.zoom.us/docs/api/)
`http://<your-canvas-domain>/plugins/zoom`

Facebook [Integración Facebook](https://www.facebook.com/events_manager2/partner_integrations)
`http://<your-canvas-domain>/plugins/facebook`

Google Drive plugin [Integración Google](https://console.developers.google.com)
`https://<your-canvas-domain>/oauth_success?service=google_drive`
`https://<your-canvas-domain/plugins/google_drive`

Kaltura [Integración Kaltura](https://developer.kaltura.com/) | [Subir video](https://knowledge.kaltura.com/help/uploading-and-ingestion?locale=es) | [Kaltura v3 Custom Descarga](https://s3.amazonaws.com/instructure-kaltura/kalturaCE_v3.0.0-instructure.tar.gz)
`http://<your-canvas-domain>/plugins/kaltura`

Linkedin [Integración LinkedIn](https://www.linkedin.com/secure/developer) 
`http://<your-canvas-domain>/plugins/linked_in`

Box - [Integración Box](https://developers.box.com/view-api/)
[API Base URL ](https://view-api.box.com/1)
`http://<your-canvas-domain>/plugins/canvadocs`

Tinychat - [Integración Tinychat](http://tinychat.com/developer/dashboard/)
`http://<your-canvas-domain>/plugins/tinychat`

Twitter - [Integración Twitter](http://dev.twitter.com/apps/new)
`http://<your-canvas-domain>/oauth_success?service=twitter`
`http://<your-canvas-domain>/plugins/twitter`

Unsplash - [Integración Unsplash](https://unsplash.com/developers)
`http://<your-canvas-domain>/plugins/unsplash`

```ruby

curl http://<your-canvas-domain>/plugins/

```

-------------------
-------------------
## Adecuar politicas para integraciones externas


```ruby
<cross-domain-policy>
<site-control permitted-cross-domain-policies="master-only"/>
<allow-access-from domain="yourdomain"/>
</cross-domain-policy>
```

-------------------
-------------------
## Links de Interes

[Vender Cursos](https://bit4learn.com/es/crear-y-vender-cursos-online/) |
[Qué es Canvas](https://bit4learn.com/es/lms/canvas-lms/) |
[Guia de Canvas](https://www.webhostingzone.org/es/blog/revolucionar-la-educacion-con-canvas-lms-guia-completa-y-analisis-de-precios) |

-------------------
-------------------
## Bibliografia


https://elearningevolve.com/blog/install-canvas-lms/

https://www.linode.com/docs/guides/install-canvas-lms-on-ubuntu-2204/#update-and-upgrade-your-ubuntu-2204-instance

https://www.linode.com/docs/guides/install-canvas-lms-on-ubuntu-2004/

https://www.postgresqltutorial.com/postgresql-getting-started/install-postgresql-linux/

http://www.postgresql.org/docs/current/static/auth-pg-hba-conf.html

https://superuser.com/questions/885330/how-can-i-upgrade-the-ruby-version-on-passenger

https://www.postgresql.org/docs/current/auth-pg-hba-conf.html

https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html#PassengerRuby

https://www.phusionpassenger.com/docs/advanced_guides/install_and_upgrade/apache/install/oss/jammy.html

https://www.phusionpassenger.com/docs/advanced_guides/developing_with_passenger/ruby/dev_ssl/apache/

https://www.phusionpassenger.com/docs/advanced_guides/developing_with_passenger/ruby/rails_integration.html

https://www.phusionpassenger.com/library/deploy/standalone/reverse_proxy.html

https://installati.one/install-libapache2-mod-passenger-ubuntu-22-04/

https://help.dreamhost.com/hc/es/articles/217955787-Servidor-Proxy

https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating

https://help.dreamhost.com/hc/es/articles/360029083351-Instalar-una-versi%C3%B3n-personalizada-de-NVM-y-Node-js

https://help.dreamhost.com/hc/es/articles/217185247-Administrador-de-versiones-de-Ruby-Ruby-Version-Manager-RVM

https://rollbar.com/blog/ruby-bundle-install-errors/#

https://rollbar.com/esap/FirstProject/settings/notifications/github/

https://wwwhatsnew.com/2023/06/01/inteligencia-artificial-para-desarrolladores-recursos-que-ayudan-a-programar/

https://www.codica.com/blog/top-ruby-gems-we-cant-live-without/

https://classic.yarnpkg.com/lang/en/docs/installing-dependencies/

https://classic.yarnpkg.com/en/docs/cli/install

https://www.phusionpassenger.com/docs/tutorials/deploy_to_production/deploying_your_app/oss/ownserver/ruby/apache/

https://vno.gooseott.com/signup?lang=es

https://github.com/kaltura/platform-install-packages/blob/Rigel-18.20.0/doc/install-kaltura-focal.md

https://www.phusionpassenger.com/documentation/Users%20guide%20Apache.html

https://www.phusionpassenger.com/docs/tutorials/deploy_to_production/installations/oss/ownserver/ruby/apache/

[[ #XYZ ]]
[[▬▬ι═══════ﺤ    -═══════ι▬▬]]
-------------------
-------------------
# Contexto

## Contexto

- contexto

-- contexto

--- contexto

* Contexto

** Contexto

*** Contexto

contexto

    usuario@servidor:~$ sudo mkdir -p /var/canvas

```
Código
```
tipo yaml ruby python bash javascript json
```bash
parama:
  option: value
parama:
  option: value
parama:
  option: value
```

[URL ALT](https://localhost) |

----------------

ס₪₪₪₪§|(Ξ≥≤≥≤≥≤ΞΞΞΞΞΞΞΞΞΞ>
https://1lineart.kulaone.com/#/
_________________
## texto

texto

```ruby

codigo

```
_________________

XXXXXX

******************

XXXX

******************

-------------------
-------------------
