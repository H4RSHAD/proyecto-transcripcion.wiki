
# Instalar en Linux


**1. Instalar virtualenv**

*pip*
```bash
sudo apt-get install python3-pip
sudo apt install python3-virtualenv
```
*virtualenv*
```bash
pip install virtualenv --break-system-packages
```
*Crear entorno virtual*
```bash
virtualenv venv 
```
*Activar entorno virtual*
```bash
source env/bin/activate
```

**Instalar requerimientos "librerias"**
```bash
pip install -r requirements.txt
```

***
**2. **🛠 Instalación de PostgreSQL****

La documentaciòn se encuentra en la pagina oficial de Postgres https://www.postgresql.org/download/linux/

*Import the repository signing key:*
```bash
sudo apt install curl ca-certificates
```
```bash
sudo install -d /usr/share/postgresql-common/pgdg
```
```bash
sudo curl -o /usr/share/postgresql-common/pgdg/apt.postgresql.org.asc --fail https://www.postgresql.org/media/keys/ACCC4CF8.asc
```
*Create the repository configuration file:*
```bash
. /etc/os-release
```
```bash
sudo sh -c "echo 'deb [signed-by=/usr/share/postgresql-common/pgdg/apt.postgresql.org.asc] https://apt.postgresql.org/pub/repos/apt $VERSION_CODENAME-pgdg main' > /etc/apt/sources.list.d/pgdg.list"
```
* Update the package lists:
```bash
sudo apt-get update
```

*Install the latest version of PostgreSQL:*

Voy a instalar la 15

```bash
sudo apt-get -y install postgresql-15
```
*Iniciar servidor de postgres:*
```bash
sudo service postgresql start
```
*Ingresar a postgre*
```bash
sudo -u postgres psql
```

*Cambiar contraseña:*

```bash
\password postgres
o
postgres-# alter user postgres whit password 'contraseña';
```
***

*Crear la base de datos para el proyecto*
```bash
postgres-# create database db_software;
```
*Migrar a la base de datos Postgres*
```bash
flask db init

flask db migrate -m "Crea la tabla Usuarios"

flask db upgrade
```

***






# Instalar en Windows
**1. **Instalar postgresql****

# Instalar en MAC
**1. **🛠 Instalación de PostgreSQL****

```bash
brew update
brew install postgresql
```


***Iniciar el servicio de PostgreSQL***
```bash
brew services start postgresql
```

***Verificar que PostgreSQL esté funcionando***
```bash
psql --version
```



2. 🐍 Instalación de Virtualenv para entornos Python

*Instalar pip (si no lo tienes)*
```bash
sudo easy_install pip
```

*Instalar virtualenv*
```bash
pip install virtualenv
```

*Crear un entorno virtual*
```bash
virtualenv env
```
*Activar el entorno virtual*
```bash
source env/bin/activate
```



