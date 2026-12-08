---
description: isc-dhcp-server
---

# DHCP - Debian 13

### Verificando la interfaz de red.  IP estática

Un servidor DHCP requiere una dirección IP fija en la tarjeta de red por la que va a repartir direcciones (por ejemplo, `ens33`, `enp0s3` o `eth0`).

1.  **Consultar el nombre exacto de la interfaz de red:**

    ```bash
    ip -c a
    ```
2.  **Configurar una IP estática en `/etc/network/interfaces`** (sustituyendo `ens33` y la subred según tu entorno):

    ```bash
    cat << 'EOF' | sudo tee -a /etc/network/interfaces

    auto ens33
    iface ens33 inet static
        address 192.168.50.1
        netmask 255.255.255.0
    EOF
    sudo systemctl restart networking
    ```

*   **Verificación:** Comprueba que la interfaz ha tomado la dirección fija:

    ```bash
    ip -4 addr show ens33
    ```

### Definir la interfaz de escucha

Edita el archivo `/etc/default/isc-dhcp-server` para indicar qué interfaz atenderá las peticiones IPv4:

```bash
sudo nano /etc/default/isc-dhcp-server
```

Asegúrate de que las líneas finales queden configuradas de esta forma (usando el nombre de tu interfaz):

```
INTERFACESv4="ens33"
#INTERFACESv6=""
```

*   **Verificación:**

    ```bash
    grep ^INTERFACES /etc/default/isc-dhcp-server
    ```

### Configurar la subred y el rango DHCP

Crea una copia de seguridad del archivo original y define una subred coherente con la IP estática de tu interfaz en `/etc/dhcp/dhcpd.conf`:

```bash
sudo cp /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.bak
cat << 'EOF' | sudo tee /etc/dhcp/dhcpd.conf
default-lease-time 600;
max-lease-time 7200;
authoritative;

subnet 192.168.50.0 netmask 255.255.255.0 {
  range 192.168.50.100 192.168.50.200;
  option routers 192.168.50.1;
  option subnet-mask 255.255.255.0;
  option domain-name-servers 8.8.8.8, 1.1.1.1;
}
EOF
```

*   **Verificación de sintaxis:** Comprueba que no existen errores antes de arrancar el servicio:

    ```bash
    sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf
    ```

***

### Iniciando el servicio

Una vez guardada una configuración válida, finaliza la instalación pendiente en `dpkg`, reinicia el servicio y habilítalo en el arranque del sistema:

```bash
sudo dpkg --configure -a
sudo systemctl restart isc-dhcp-server
sudo systemctl enable isc-dhcp-server
```

*   **Verificación final:** Confirma que el servicio se encuentra activo y en ejecución (`active (running)`):

    ```bash
    sudo systemctl status isc-dhcp-server
    ```

### Notas Adicionales para Debian 13 (`trixie`)

**Alternativa recomendada:** En Debian 13, ISC ha marcado `isc-dhcp-server` como legado (_EOL_), siendo **`kea-dhcp4-server`** su sucesor oficial recomendado para nuevos despliegues.
