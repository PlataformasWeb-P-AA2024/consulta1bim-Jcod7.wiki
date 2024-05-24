# Procedimiento

## 1. Importe la clave pública utilizada por el sistema de gestión de paquetes.

Desde una terminal, ejecuta el siguiente comando para importar la clave GPG pública de MongoDB desde [este enlace](https://www.mongodb.org/static/pgp/server-7.0.asc):

```bash
wget -qO- https://www.mongodb.org/static/pgp/server-7.0.asc | sudo tee /etc/apt/trusted.gpg.d/server-7.0.asc
```

El comando anterior escribe la clave GPG en la `/etc/apt/trusted.gpg.d` carpeta de tu sistema e imprime la clave en tu terminal. No es necesario copiar ni guardar la clave que se imprime en el terminal.

Si recibes un error indicando que gnupg no está instalado, realiza los siguientes pasos:

- Instala gnupg y sus bibliotecas requeridas usando el siguiente comando:

```bash
sudo apt-get install gnupg
```

- Vuelve a intentar importar la clave:

```bash
wget -qO- https://www.mongodb.org/static/pgp/server-7.0.asc | sudo tee /etc/apt/trusted.gpg.d/server-7.0.asc
```

## 2. Cree un archivo de lista para MongoDB.

Crea el archivo de lista `/etc/apt/sources.list.d/mongodb-org-7.0.list` para tu versión de Ubuntu.

- Para Ubuntu 22.04 (Jammy):

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
```

## 3. Vuelva a cargar la base de datos del paquete local.

Emita el siguiente comando para recargar la base de datos del paquete local:

```bash
sudo apt-get update
```

## 4. Instale el paquete `mongosh`.

`mongosh` admite OpenSSL. También puede configurarlo `mongosh` para utilizar la instalación de OpenSSL de su sistema.

- Para instalar la última versión estable de `mongosh` con las bibliotecas OpenSSL incluidas:

```bash
sudo apt-get install -y mongodb-mongosh
```

- Para instalar `mongosh` con sus bibliotecas OpenSSL 1.1:

```bash
sudo apt-get install -y mongodb-mongosh-shared-openssl11
```

- Para instalar `mongosh` con sus bibliotecas OpenSSL 3.0:

```bash
sudo apt-get install -y mongodb-mongosh-shared-openssl3
```

## 5. Confirme que `mongosh` se instaló correctamente.

Para confirmar que `mongosh` se instaló correctamente, ejecute el siguiente comando:

```bash
mongosh --version
```

Tu terminal debería responder con la versión de `mongosh` que tienes instalada.
