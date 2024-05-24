# Instalación de MongoDB Community Edition

## 1. Importar la clave pública utilizada por el sistema de gestión de paquetes

Desde una terminal, instala gnupg y curl si aún no están disponibles:

```bash
sudo apt-get install gnupg curl
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/instala%20gnupg%20y%20curl.png)

Para importar la clave pública GPG de MongoDB, ejecuta el siguiente comando:

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/importar%20la%20clave%20p%C3%BAblica%20GPG.png)

## 2. Crear un archivo de lista para MongoDB

Crea el archivo de lista `/etc/apt/sources.list.d/mongodb-org-7.0.list` para tu versión de Ubuntu 22.04.


```bash
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/Crear%20archivo%20lista.png)

## 3. Vuelva a cargar la base de datos del paquete local

Emita el siguiente comando para recargar la base de datos del paquete local:

```bash
sudo apt-get update
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/cargar%20base%20datos%20.png)

## 4. Instalar los paquetes de MongoDB

Puedes instalar la última versión estable de MongoDB o una versión específica de MongoDB.

- **Instalar la última versión de MongoDB:**

```bash
sudo apt-get install -y mongodb-org
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/instalar%20la%20%C3%BAltima%20versi%C3%B3n%20mongo.png)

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
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/mongo%20versi%C3%B3n.png)

Tu terminal debería responder con la versión de mongosh que tienes instalada.

Habilita e inicia el servicio MongoDB:

```bash
sudo systemctl enable mongod
```
```bash
sudo systemctl start mongod
```

## 6. Descarga e instalación MongoDB Compass

### 1. Descarga MongoDB Compass.

```bash
wget https://downloads.mongodb.com/compass/mongodb-compass_1.43.0_amd64.deb
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/Descarga%20MongoDB.png)

### 2. Instalación MongoDB Compass

```bash
sudo dpkg -i mongodb-compass_1.43.0_amd64.deb
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/Instalaci%C3%B3n%20MongoDB%20Compass.png)

### 3. Iniciar MongoDB Compass

```bash
mongodb-compass
```
![](https://raw.githubusercontent.com/PlataformasWeb-P-AA2024/consulta1bim-Jcod7/main/img/Iniciar%20MongoDB%20Compass.png)

## 7. Bibliográfica 


* [Instalación de MongoDB en Ubuntu](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#std-label-install-mdb-community-ubuntu)
* [Instalación de MongoDB Compass](https://www.mongodb.com/docs/compass/current/install/)
* [¿Qué es MongoDB? - Pure Storage](https://www.purestorage.com/es/knowledge/what-is-mongodb.html)






