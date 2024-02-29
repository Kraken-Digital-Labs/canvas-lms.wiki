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






## Configuración de variable de entorno para canvas

```javascript
cd /var/canvas/
cp .env.example .env
ECOSYSTEM_SECRET=$(openssl rand -hex 32)
ECOSYSTEM_KEY=$(openssl rand -hex 32)
CIPHER_PASSWORD=$(openssl rand -hex 16)
sed -i "s/^\(NODE_ENV=\).*/\1production/; s/^\(ECOSYSTEM_SECRET=\).*/\1$ECOSYSTEM_SECRET/; s/^\(ECOSYSTEM_KEY=\).*/\1$ECOSYSTEM_KEY/; s/^\(CIPHER_PASSWORD=\).*/\1$CIPHER_PASSWORD/" .env
```


## Arrancar Canvas LMS al inicio

```yaml
sudo ln -s /var/canvas/script/canvas_init /etc/init.d/canvas_init
sudo update-rc.d canvas_init defaults
sudo /etc/init.d/canvas_init start
```