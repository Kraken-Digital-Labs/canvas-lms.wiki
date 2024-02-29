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









## Arrancar Canvas LMS al inicio

```
sudo ln -s /var/canvas/script/canvas_init /etc/init.d/canvas_init
sudo update-rc.d canvas_init defaults
sudo /etc/init.d/canvas_init start
```