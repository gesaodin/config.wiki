Sandra Server Enterprise, versiones bajo linux: Fedora 30+, CentOS 7+, Redhat


## Requerimientos
* Mongodb 4+
* MysqlServer 6+
* Golang 1.9+


```sh 
# Instalacion desde script como root
# @author crash.madover@gmail.com
curl --proto '=https' --tlsv1.2 -sSf --insecure -O https://code-epic.com/sandra-enterprise/install.sh
chmod +x install.sh
sudo ./install.sh
```


***

## Preparando - Base de Datos
Una base de datos se encarga no solo de almacenar datos, sino también de conectarlos entre sí en una unidad lógica. En términos generales, una base de datos es un conjunto de datos estructurados que pertenecen a un mismo contexto y, en cuanto a su función, se utiliza para administrar de forma electrónica grandes cantidades de información.


### MongoDB
Requiere tener instalada las [MongoDB-Tools](https://www.mongodb.com/try/download/database-tools)
para restaurar la informacion de base

```sh

curl --proto '=https' --tlsv1.2 -sSf --insecure -O https://code-epic.com/sandra-enterprise/db/mongo.sse.x64-86.tgz
tar xvf sse.x64-86.tgz
mongorestore --db code-epic dump/code-epic

```
### Mysql Server
Esquemas de seguridad y de Workflow

```sh

curl --proto '=https' --tlsv1.2 -sSf --insecure -O https://code-epic.com/sandra-enterprise/db/security.sse.x64-86.tgz
tar xvf security.sse.x64-86.tgz
mysql -u root -p  code_epic < security.sse.x64-86.sql
mysql -u root -p  code_epic < workflow.sse.x64-86.sql

```
