# Nginx en Alpine Linux

### Requisitos previos

* Tener una máquina con **Alpine Linux** instalada y con acceso a Internet.
* Acceso a la terminal con privilegios de superusuario (`root`).

### Instalación del paquete Nginx

Actualiza los índices de los repositorios e instala el paquete oficial de Nginx:

```sh
apk update
apk add nginx
```

**Verificación:** Comprueba que se ha instalado correctamente consultando su versión:

```sh
nginx -v
```

### Gestión del servicio con OpenRC

Inicia el servicio de Nginx en el momento y habilítalo para que arranque automáticamente cada vez que se inicie el sistema:

```sh
rc-service nginx start
rc-update add nginx default
```

**Verificación:** Comprueba que el estado del servicio es activo (`started`):

```sh
rc-service nginx status
```

### Configuración de una Página Web de Prueba

Por defecto, la configuración de Alpine Linux (`/etc/nginx/http.d/default.conf`) devuelve un error `404 Not Found` por seguridad hasta que se define un directorio raíz.

1.  **Crear el directorio web y un archivo HTML inicial:**

    ```sh
    mkdir -p /var/www/localhost/htdocs
    echo "<h1>Nginx funcionando en Alpine Linux</h1>" > /var/www/localhost/htdocs/index.html
    ```
2.  **Configurar el bloque del servidor (`default.conf`):**

    ```sh
    cat << 'EOF' > /etc/nginx/http.d/default.conf
    server {
        listen 80 default_server;
        listen [::]:80 default_server;

        root /var/www/localhost/htdocs;
        index index.html;

        location / {
            try_files $uri $uri/ =404;
        }
    }
    EOF
    ```
3.  **Validar la configuración y recargar el servicio:**

    ```sh
    nginx -t && rc-service nginx reload
    ```

*   **Verificación local:** Comprueba la respuesta del servidor desde la propia terminal:

    ```sh
    wget -qO- http://localhost
    ```

### Acceso desde el equipo anfitrión (VMware)

Para visualizar la página desde el navegador de tu ordenador principal (fuera de la máquina virtual), consulta la dirección IP asignada a la interfaz de red de Alpine:

```sh
ip -4 addr show eth0
```

Introduce la dirección IP que aparece junto a `inet` (por ejemplo, `http://192.168.x.x`) en la barra de direcciones de tu navegador web.

### Resumen de comandos

| Acción                                 | Comando                            |
| -------------------------------------- | ---------------------------------- |
| Iniciar Nginx                          | `rc-service nginx start`           |
| Detener Nginx                          | `rc-service nginx stop`            |
| Reiniciar Nginx                        | `rc-service nginx restart`         |
| Recargar configuración sin cortes      | `rc-service nginx reload`          |
| Verificar sintaxis de archivos `.conf` | `nginx -t`                         |
| Ver registros de errores               | `tail -f /var/log/nginx/error.log` |
