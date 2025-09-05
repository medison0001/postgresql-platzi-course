# Apuntes de la instalación de PostgreSQL en Ubuntu

En la clase tomé nota del proceso que seguimos para instalar y configurar PostgreSQL en Ubuntu.  
Aquí dejo los pasos que realicé:

## Instalación inicial

Primero instalamos PostgreSQL con el siguiente comando:

```bash
sudo apt install postgresql
```

Luego nos movimos a la carpeta `/etc`, que es donde se encuentran los archivos de configuración:

```bash
cd /etc
```

En esa ruta se instala la carpeta principal de PostgreSQL.  
En mi caso, dentro de ella encontré una carpeta llamada **main**, que contenía los archivos de configuración.  

![Instalación de PostgreSQL](./assets/Instalacion01.png)  
![Instalación de PostgreSQL](./assets/Instalacion02.png)  

## Configuración de `postgresql.conf`

Actualicé el archivo `postgresql.conf` con la siguiente línea para aceptar conexiones externas:

```bash
listen_addresses = '*'
```

## Configuración del usuario `postgres`

Entré a la consola de PostgreSQL con:

```bash
sudo -u postgres psql template1
```

Y cambié la contraseña del usuario `postgres` con:

```sql
ALTER USER postgres WITH ENCRYPTED PASSWORD 'Pl1tz3_r5l2s';
```

## Configuración de `pg_hba.conf`

En el archivo `pg_hba.conf` hice las siguientes modificaciones:

```bash
hostssl template1       postgres        172.29.32.255/24        scram-sha-256
host    all             postgres        0.0.0.0/0               scram-sha-256
```

## Reiniciar y verificar el servicio

Después de modificar los archivos de configuración, reinicié PostgreSQL:

```bash
sudo systemctl restart postgresql.service
```

Y confirmé que el servicio estuviera activo:

```bash
sudo service postgresql status
```

## Instalación del cliente

Finalmente, instalé el cliente de PostgreSQL con:

```bash
sudo apt install postgresql-client
```

---

📌 **Nota personal:** Estos pasos me funcionaron para dejar PostgreSQL instalado y configurado en Ubuntu.  
Es importante reiniciar el servicio cada vez que se hagan cambios en los archivos de configuración.
