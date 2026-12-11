---
description: Arquitectura Web Segura
---

# Implementación ModSecurity

## Alpine Linux, Debian 13 (Router/DHCP/IPTables) y WAF con ModSecurity

Esta es una recopilación de la configuración de toda la topología de red desplegada en VMware para testear tanto IPTables como ModSecurity.

### Topología&#x20;

La infraestructura consta de tres VM interconectadas mediante un **LAN Segment** aislado en VMware (`10.10.10.0/24`):

| Máquina Virtual                         | Rol en la Red                                                                      | Dirección IP                                            | Servicios Activos                                                                                                                                                       |
| --------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Debian (Router - WAF)**               | Gateway, servidor DHCP, FW L3/L4 y FW de Aplicación Web (Capa 7) más Proxy Inverso | Externa (`172.16.220.132`) / Interna (`10.10.10.10/24`) | <p><code>isc-dhcp-server</code>, <code>iptables</code> (<code>DNAT</code> puerto 88)<br><br><code>nginx</code>, <code>ModSecurity v3</code>, <code>OWASP CRS</code></p> |
| **Alpine Linux (server web con nginx)** | Servidor web interno (Backend)                                                     | `10.10.10.50` (vía DHCP)                                | `nginx` (puerto `88`)                                                                                                                                                   |
| **Debian Clone (server web con nginx)** | Servidor web interno (Backend)                                                     | `10.10.10.51 (vía DHCP)`                                | `nginx` (puerto `80`)                                                                                                                                                   |
|                                         |                                                                                    |                                                         |                                                                                                                                                                         |

El esquema de la topología de red se ve más claramente en la siguiente imagen:

<figure><img src="../../.gitbook/assets/image (970).png" alt=""><figcaption></figcaption></figure>

#### Flujo de Tráfico

* **Acceso directo al backend (Puerto 88):** `Cliente`  > `Debian Router (172.16.220.132:80)` > `IPTables DNAT` > `Alpine Linux (10.10.10.50:88)`.
* **Acceso protegido por WAF (Puerto 80):** `Cliente`  > `Debian WAF (10.10.10.51:80)` > `Inspección ModSecurity + OWASP CRS`  > `proxy_pass` hacia el servidor destino.

### Configuración de Alpine Linux (IP - `10.10.10.50/24`)

#### 2.1. Instalación básica en VMware

Tras instalar el sistema en disco mediante `setup-alpine`, habilitar el repositorio `community`, crear el usuario con permisos de `sudo` e instalar las herramientas de integración:

```sh
# Activar repositorio community y actualizar
sed -i '/community/s/^#//' /etc/apk/repositories
apk update && apk upgrade

# Instalar VMware Tools y sudo
apk add open-vm-tools sudo
rc-update add open-vm-tools boot
rc-service open-vm-tools start

# Configurar permisos sudo para el usuario estándar (ej. kirby)
addgroup kirby wheel
echo "%wheel ALL=(ALL:ALL) ALL" > /etc/sudoers.d/wheel
chmod 0440 /etc/sudoers.d/wheel
```

#### 2.2. Configuración de red por DHCP

Configurar `/etc/network/interfaces` para obtener dirección IP dinámica desde el servidor DHCP de Debian en el _LAN Segment_:

```sh
cat << 'EOF' | sudo tee /etc/network/interfaces
auto lo
iface lo inet loopback

auto eth0
iface eth0 inet dhcp
EOF

sudo rc-service networking restart
```

#### 2.3. Instalación y configuración de Nginx

Instalar Nginx, habilitar su inicio automático y crear la página web de destino:

```sh
sudo apk add nginx
sudo rc-service nginx start
sudo rc-update add nginx default

sudo mkdir -p /var/www/localhost/htdocs
echo "<h1>Web servida desde Alpine Linux</h1>" | sudo tee /var/www/localhost/htdocs/index.html

cat << 'EOF' | sudo tee /etc/nginx/http.d/default.conf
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

sudo nginx -t && sudo rc-service nginx reload
```

### Configuración de Debian 13 como Router, DHCP e IPTables

#### 3.1. Servidor DHCP (`isc-dhcp-server`)

Definir la interfaz de escucha interna en `/etc/default/isc-dhcp-server` (`INTERFACESv4="ens37"`) y configurar el ámbito de red en `/etc/dhcp/dhcpd.conf`:

```shellscript
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 10.10.10.0 netmask 255.255.255.0 {
  range 10.10.10.50 10.10.10.60;
  option routers 10.10.10.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 1.1.1.1;
}
```

```bash
sudo systemctl restart isc-dhcp-server
sudo systemctl enable isc-dhcp-server
```

#### 3.2. Reenvío IP y reglas IPTables (`DNAT` Puerto 88)

Habilitar el enrutamiento en el kernel de forma permanente y redirigir el tráfico externo del puerto `88` hacia el puerto `80` de Alpine Linux (`10.10.10.50`):

```bash
# Activar IP Forwarding permanente
echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ipforward.conf
sudo sysctl -p /etc/sysctl.d/99-ipforward.conf

# Regla DNAT para acceder a Alpine vía puerto 88
sudo iptables -t nat -I PREROUTING 1 -d 172.16.220.132 -p tcp --dport 88 -j DNAT --to-destination 10.10.10.50:80

# Guardar reglas de forma permanente
sudo apt install -y iptables-persistent
sudo netfilter-persistent save
sudo systemctl enable netfilter-persistent
```

### Despliegue de ModSecurity v3 y OWASP CRS en Debian 13 (router)(`10.10.10.10/24`)

#### 4.1. Compilación de `libmodsecurity` y Conector Nginx

Instalar dependencias, compilar la librería base `libmodsecurity` con todos sus submódulos y generar el módulo dinámico compatible con Nginx:

```bash
sudo apt update
sudo apt install -y apt-utils autoconf automake build-essential \
  git libcurl4-openssl-dev libgeoip-dev liblmdb-dev libpcre2-dev \
  libtool libxml2-dev libyajl-dev pkgconf wget zlib1g-dev nginx

# Compilar libmodsecurity
cd /opt
sudo git clone --depth 1 -b v3/master --single-branch https://github.com/owasp-modsecurity/ModSecurity
cd ModSecurity
sudo git submodule update --init --recursive
sudo ./build.sh
sudo ./configure
sudo make -j$(nproc)
sudo make install
sudo ldconfig

# Compilar conector ModSecurity-nginx
cd /opt
sudo git clone --depth 1 https://github.com/owasp-modsecurity/ModSecurity-nginx.git
NGINX_VER=$(sudo nginx -v 2>&1 | sed -n 's/.*nginx\/\([0-9.]*\).*/\1/p')
sudo wget "https://nginx.org/download/nginx-${NGINX_VER}.tar.gz"
sudo tar -xzf "nginx-${NGINX_VER}.tar.gz"
cd "/opt/nginx-${NGINX_VER}"
sudo ./configure --with-compat --add-dynamic-module=../ModSecurity-nginx
sudo make modules
sudo mkdir -p /etc/nginx/modules
sudo cp objs/ngx_http_modsecurity_module.so /etc/nginx/modules/
```

#### 4.2. Configuración del motor WAF y Reglas OWASP CRS

Activar el modo de bloqueo (`SecRuleEngine On`), descargar el conjunto de reglas **OWASP Core Rule Set** y preparar el registro de auditoría:

```bash
sudo mkdir -p /etc/nginx/modsec
sudo cp /opt/ModSecurity/modsecurity.conf-recommended /etc/nginx/modsec/modsecurity.conf
sudo cp /opt/ModSecurity/unicode.mapping /etc/nginx/modsec/
sudo sed -i 's/SecRuleEngine DetectionOnly/SecRuleEngine On/' /etc/nginx/modsec/modsecurity.conf

# Descargar reglas OWASP CRS
cd /etc/nginx/modsec
sudo git clone --depth 1 https://github.com/coreruleset/coreruleset.git
cd /etc/nginx/modsec/coreruleset
sudo cp crs-setup.conf.example crs-setup.conf
sudo cp rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf.example rules/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf
sudo cp rules/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf.example rules/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf

# Crear archivo maestro de reglas
cat << 'EOF' | sudo tee /etc/nginx/modsec/main.conf
Include /etc/nginx/modsec/modsecurity.conf
Include /etc/nginx/modsec/coreruleset/crs-setup.conf
Include /etc/nginx/modsec/coreruleset/rules/*.conf
EOF

# Permisos para el registro de auditoría
sudo touch /var/log/modsec_audit.log
sudo chown www-data:www-data /var/log/modsec_audit.log
```

#### 4.3. Configuración de Nginx como Proxy Inverso protegido

Habilitar ModSecurity en el servidor virtual `/etc/nginx/sites-available/default` y reenviar las peticiones limpias hacia el servidor interno:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    modsecurity on;
    modsecurity_rules_file /etc/nginx/modsec/main.conf;

    location / {
        proxy_pass http://10.10.10.50;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Validar y recargar el servicio:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Verificación y pruebas

1.  **Acceso directo a Alpine vía IPTables (Puerto 88):**

    ```bash
    curl -i http://172.16.220.132:88/
    # Resultado esperado: HTTP/1.1 200 OK
    ```
2.  **Tráfico legítimo a través del WAF (Puerto 80):**

    ```bash
    curl -i http://10.10.10.51/
    # Resultado esperado: HTTP/1.1 200 OK
    ```
3.  **Bloqueo de ataques mediante ModSecurity + OWASP CRS:**

    ```bash
    # Inyección SQL (SQLi)
    curl -i "http://IP_PUB/?id=1'%20OR%20'1'='1"

    # Cross-Site Scripting (XSS)
    curl -i "http://IP_PUB/?q=<script>alert(1)</script>"

    # Path Traversal
    curl -i "http://IP_PUB/?file=../../../../etc/passwd"
    # Resultado esperado en los tres casos: HTTP/1.1 403 Forbidden
    ```
4.  **Auditoría de incidentes interceptados:**

    ```bash
    sudo grep -E "Message:|Action:|GET " /var/log/modsec_audit.log
    ```



### Testear el acceso a la web de Alpine Linux  (IPTables)

Para comprobar que el redireccionamiento de puertos (`DNAT`) en IPTables funciona, debemos lanzar la prueba desde fuera de `VM-Route` , o sea, desde el navegador o la terminal del equipo anfitrión.&#x20;

Las peticiones lanzadas desde dentro del propio `VM-Route` no atraviesan la cadena `PREROUTING` del firewall y no activan la regla del puerto 88.

```shellscript
ip -4 addr show
sudo iptables -t nat -L PREROUTING -n -v --line-numbers
```

Comprobamos que la regla `1` muestra `tcp dpt:88 to:10.10.10.50:80`.

<figure><img src="../../.gitbook/assets/image (971).png" alt=""><figcaption></figcaption></figure>

Desde el equipo anfitrión ejecutamos `curl` apuntando al puerto `88` de la IP externa de `VM-Route:`

```shellscript
curl -i http://172.16.220.132:88/
```

<figure><img src="../../.gitbook/assets/image (972).png" alt="" width="261"><figcaption></figcaption></figure>

### Prueba de contraste de arquitectura&#x20;

Ahora lanzamos una firma de ataque contra el puerto `88` frente al puerto `80`, comprobamos que el puerto `88` va directo a Alpine sin pasar por ModSecurity (`200 OK`), mientras que el puerto `80` pasa por el WAF (`403 Forbidden`):

```shellscript
curl -I "http://172.16.220.132:88/?id=1'%20OR%20'1'='1"
curl -I "http://172.16.220.132:80/?id=1'%20OR%20'1'='1"
```

<figure><img src="../../.gitbook/assets/image (973).png" alt="" width="563"><figcaption><p>La petición al puerto <code>88</code> devuelve <code>HTTP/1.1 200 OK</code> mostrando el HTML alojado en Alpine Linux (<code>10.10.10.50</code>).</p></figcaption></figure>

Desde la `VM-Route`  volvemos a listar las tablas `nat` y `filter` y podemos confirmar que los contadores de paquetes subieron tras la nueva petición:

<figure><img src="../../.gitbook/assets/image (974).png" alt=""><figcaption></figcaption></figure>

En `Alpine Linux` (`10.10.10.50`)  revisamos las últimas líneas del registro de accesos de Nginx:

```shellscript
sudo tail -n 5 /var/log/nginx/access.log
```

<figure><img src="../../.gitbook/assets/image (975).png" alt=""><figcaption></figcaption></figure>

_Y verificamos que &#x65;_&#x6C; contador `pkts` de la regla `dpt:88` en `VM-Route` se incrementa y en el `access.log` de Alpine aparece registrada la petición `GET / HTTP/1.1" 200`.

### Links

* [https://wafplanet.com/guides/nginx-modsecurity-setup/](https://wafplanet.com/guides/nginx-modsecurity-setup/)&#x20;
* [https://modsecurity.org](https://modsecurity.org/)
