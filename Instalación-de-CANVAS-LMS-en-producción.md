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
----------------

## Instalación de SSL en Apache

Configuración adicional de Apache2 para la instalación de SSL

```ruby

sudo certbot --apache -d lms.paisdelconocimiento.org

```

## Renovación en crontab -e:

Renovación cada 90 días de los certificados SSL

```ruby

0 0 * * * /usr/bin/certbot renew --quiet

```

## Configuración adicional de Apache2 y sus módulos adicionales

En /etc/apache2/mods-available/passenger.conf adecuar las siguientes lineas

```python

sudo apt install libapache2-mod-passenger libapache2-mod-xsendfile
sudo a2enmod proxy_http rewrite passenger ssl
sudo systemctl restart apache2

```

## Configuración adicional de Apache2 para adecuar Passenger

En /etc/apache2/mods-available/passenger.conf adecuar las siguientes lineas

```python

PassengerDefaultUser canvas
PassengerStartTimeout 180
PassengerPreloadBundler On
#PassengerFriendlyErrorPages On habilitar para debug

```

## Configuración de ProxyPass

En /etc/apache2/sites-available/canvas.conf adecuar las siguientes lineas


```python

ProxyPass /api/session http://localhost:3001/api/session
ProxyPassReverse /api/session http://localhost:3001/api/session

```

## Configuración de Canvas RCE API:

Instalación de Canvas RCE API

```ruby
cd /var/canvas
git clone https://github.com/instructure/canvas-rce-api.git
cd canvas-rce-api
npm install --production
npm audit fix

```

## Configuraciones adicionales para Canvas Data Secrets:

Cambiar /var/canvas/config/vault_contents.yml:

```yaml
'app-canvas/data/secrets':
  data:
    canvas_security:
      encryption_secret: "YOUR_ECOSYSTEM_KEY"
      signing_secret: "YOUR_ECOSYSTEM_SECRET"

```


## Configuración de variable de entorno para canvas

```ruby
cd /var/canvas/
cp .env.example .env
ECOSYSTEM_SECRET=$(openssl rand -hex 32)
ECOSYSTEM_KEY=$(openssl rand -hex 32)
CIPHER_PASSWORD=$(openssl rand -hex 16)
sed -i "s/^\(NODE_ENV=\).*/\1production/; s/^\(ECOSYSTEM_SECRET=\).*/\1$ECOSYSTEM_SECRET/; s/^\(ECOSYSTEM_KEY=\).*/\1$ECOSYSTEM_KEY/; s/^\(CIPHER_PASSWORD=\).*/\1$CIPHER_PASSWORD/" .env
```

## Configuración adicional de X-Sendfile:

En /var/canvas/config/environments/production-local.rb adecuar las siguientes lineas

```ruby

config.action_dispatch.x_sendfile_header = 'X-Sendfile'

```

## Arrancar Canvas LMS al inicio

```ruby
sudo ln -s /var/canvas/script/canvas_init /etc/init.d/canvas_init
sudo update-rc.d canvas_init defaults
sudo /etc/init.d/canvas_init start
```