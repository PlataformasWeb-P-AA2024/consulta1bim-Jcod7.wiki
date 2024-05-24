# Instalación de MongoDB Community Edition

## 1. Importar la clave pública utilizada por el sistema de gestión de paquetes

Desde una terminal, instala gnupg y curl si aún no están disponibles:

```bash
sudo apt-get install gnupg curl
```

Para importar la clave pública GPG de MongoDB, ejecuta el siguiente comando:

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor
```

## 2. Crear un archivo de lista para MongoDB

Crea el archivo de lista `/etc/apt/sources.list.d/mongodb-org-7.0.list` para tu versión de Ubuntu 22.04.


```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
```

## 3. Vuelva a cargar la base de datos del paquete local

Emita el siguiente comando para recargar la base de datos del paquete local:

```bash
sudo apt-get update
```

## 4. Instalar los paquetes de MongoDB

Puedes instalar la última versión estable de MongoDB o una versión específica de MongoDB.

- **Instalar la última versión de MongoDB:**

```bash
sudo apt-get install -y mongodb-org
```

- **Opcional:** Aunque puedes especificar cualquier versión disponible de MongoDB, apt-get actualizará los paquetes cuando haya una versión más reciente disponible. Para evitar actualizaciones no deseadas, puedes fijar el paquete en la versión instalada actualmente:

```bash
echo "mongodb-org hold" | sudo dpkg --set-selections
echo "mongodb-org-database hold" | sudo dpkg --set-selections
echo "mongodb-org-server hold" | sudo dpkg --set-selections
echo "mongodb-mongosh hold" | sudo dpkg --set-selections
echo "mongodb-org-mongos hold" | sudo dpkg --set-selections
echo "mongodb-org-tools hold" | sudo dpkg --set-selections
```

## 5. Confirme que mongosh se instaló correctamente

Para confirmar que mongosh se instaló correctamente, ejecute el siguiente comando:

```bash
mongosh --version
```

Tu terminal debería responder con la versión de mongosh que tienes instalada.
