# IPTables

### IPTables en Debian 13

### Revisión de reglas  activas

Antes de eliminar o modificar cualquier regla, es imprescindible listar las reglas con su numeración exacta e identificar a qué tabla y cadena pertenecen.

1.  **Listar reglas de filtrado (`filter` - cadenas `INPUT`, `FORWARD`, `OUTPUT`):**

    ```bash
    sudo iptables -L -n -v --line-numbers
    ```
2.  **Listar reglas de traducción de direcciones (`nat` - cadenas `PREROUTING`, `POSTROUTING`):**

    ```bash
    sudo iptables -t nat -L -n -v --line-numbers
    ```
3.  **Comprobar el estado del reenvío de paquetes en el kernel (`ip_forward`):**

    ```bash
    sysctl net.ipv4.ip_forward
    ```

    _(Debe devolver `net.ipv4.ip_forward = 1` para que Debian enrute tráfico entre interfaces)._
4.  **Revisar reglas nativas de `nftables` (opcional en Debian 13):**

    ```bash
    sudo nft list ruleset
    ```

### Eliminar reglas existentes (`-D`)

La numeración de las reglas se reinicia dentro de cada cadena. Para eliminar una regla con `-D` (_Delete_), se debe indicar la tabla (si es `nat`), el nombre exacto de la cadena y el número de fila.

#### A. Reglas en la tabla principal (`filter`)

*   **Eliminar la regla 1 de `FORWARD`** (tráfico entre redes/VMs):

    ```bash
    sudo iptables -D FORWARD 1
    ```
*   **Eliminar la regla 1 de `INPUT`** (tráfico entrante hacia Debian):

    ```bash
    sudo iptables -D INPUT 1
    ```
*   **Eliminar la regla 1 de `OUTPUT`** (tráfico saliente desde Debian):

    ```bash
    sudo iptables -D OUTPUT 1
    ```

#### B. Reglas en la tabla `nat` (como `DNAT` o `MASQUERADE`)

En reglas de redirección de puertos como la siguiente:

```
num   pkts bytes target     prot opt in     out     source               destination
1        0     0 DNAT       tcp  --  *      *       0.0.0.0/0            172.16.220.132       tcp dpt:80 to:10.10.10.11:80
```

`DNAT` es la acción (_target_), mientras que la cadena suele ser **`PREROUTING`** (o `OUTPUT` si se generó localmente).

*   **Eliminar la regla 1 de `PREROUTING` en la tabla `nat`:**

    ```bash
    sudo iptables -t nat -D PREROUTING 1
    ```
*   **Eliminar la regla 1 de `POSTROUTING` en la tabla `nat`** (enmascaramiento/salida a Internet):

    ```bash
    sudo iptables -t nat -D POSTROUTING 1
    ```

> **Nota importante:** Al borrar una regla, las reglas inferiores de esa cadena suben una posición automáticamente. Si vas a eliminar varias reglas, empieza por el número más alto o vuelve a listar las posiciones antes de cada borrado.

### Insertar o reemplazar una Regla (`-I`)

`iptables` no permite editar una regla directamente en línea; el procedimiento estándar consiste en eliminarla e insertarla de nuevo en la posición deseada usando **`-I`** (_Insert_).

*   **Ejemplo de actualización de regla `DNAT` en la posición 1 de `PREROUTING`** (sustituyendo `NUEVA_IP` por la dirección destino actualizada):

    ```bash
    sudo iptables -t nat -I PREROUTING 1 -d 172.16.220.132 -p tcp --dport 80 -j DNAT --to-destination NUEVA_IP:80
    ```
*   **Ejemplo de actualización de regla `FORWARD` en la posición 1:**

    ```bash
    sudo iptables -I FORWARD 1 -i ens37 -o ens33 -j ACCEPT
    ```
*   **Verificación de sintaxis:**

    ```bash
    sudo iptables -t nat -S PREROUTING
    sudo iptables -S FORWARD
    ```

### Guardar las reglas de manera permanente

Por defecto, los cambios realizados con `iptables` residen únicamente en memoria RAM y se pierden al reiniciar el sistema.

1.  **Instalar `iptables-persistent`:**

    ```bash
    sudo apt update
    sudo apt install iptables-persistent
    ```

    _(Durante la instalación, selecciona **Sí / Yes** cuando pregunte si deseas guardar las reglas actuales de IPv4 e IPv6)._
2.  **Guardar manualmente cualquier cambio posterior (`filter` y `nat`):** Cada vez que añadas, modifiques o borres una regla, actualiza los archivos en disco ejecutando:

    ```bash
    sudo netfilter-persistent save
    ```

    *   **Verificación del archivo guardado:**

        ```bash
        sudo cat /etc/iptables/rules.v4
        ```
3.  **Asegurar el arranque automático del servicio:**

    ```bash
    sudo systemctl enable netfilter-persistent
    sudo systemctl status netfilter-persistent
    ```
4.  **Hacer permanente el reenvío IPv4 (`ip_forward`):**

    ```bash
    echo "net.ipv4.ip_forward=1" | sudo tee /etc/sysctl.d/99-ipforward.conf
    sudo sysctl -p /etc/sysctl.d/99-ipforward.conf
    ```

***

### Resumen de comandos

| Acción                                   | Comando                                        |
| ---------------------------------------- | ---------------------------------------------- |
| Listar tabla `filter` numerada           | `sudo iptables -L -n -v --line-numbers`        |
| Listar tabla `nat` numerada              | `sudo iptables -t nat -L -n -v --line-numbers` |
| Borrar regla `N` de `FORWARD`            | `sudo iptables -D FORWARD N`                   |
| Borrar regla `N` de `PREROUTING` (`nat`) | `sudo iptables -t nat -D PREROUTING N`         |
| Guardar cambios en disco                 | `sudo netfilter-persistent save`               |
| Recargar reglas desde disco              | `sudo netfilter-persistent reload`             |
