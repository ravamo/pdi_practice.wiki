# Cluster

Si desea acelerar el procesamiento de sus transformaciones, considere configurar un clúster con Carte. Un clúster Carte consta de dos o más servidores Carte esclavos y un servidor maestro. Cuando ejecuta una transformación, las diferentes partes de la misma se distribuyen entre los nodos del servidor esclavo Carte para su procesamiento, mientras que el nodo del servidor maestro Carte realiza un seguimiento del progreso.

Aquí hay dos tipos:
1. **Static Carte cluster**: tiene un esquema fijo que especifica un nodo maestro y dos o más nodos esclavos. En un clúster estático, especifica los nodos en un clúster en tiempo de diseño, antes de ejecutar la transformación o el trabajo.

2. **Dynamic Carte Cluster**: Este procedimiento solo es necesario para los escenarios de clústeres dinámicos en los que un servidor Carte controlará varias instancias de Carte esclavos.

Las siguientes instrucciones explican cómo crear archivos carte-master-config.xml y carte-slave-config.xml.
Puede cambiar el nombre de estos archivos si lo desea, pero debe especificar el contenido de los archivos según las instrucciones.

### Cambiar el password de carte
Para cambiar el password de carte tenemos que ejecutar
```bash
sh encr.sh -carte yourpassword
```
Despues vamos al fichero y cambiamos el string por el nuevo que hemos generado
```bash
vi ./pwd/kettle.pwd
```
### Cambiar el password de carte
```bash
./carte.s 127.0.0.1 8081 -s -p cluster -u cluster
```
O mediante URL
```
http://localhost:8081/kettle/stopCarte
```
## Singel Node (Trabajo en remoto)
Lo que vamos hacer es ir a la carpeta donde tenemos data-integration en los servidores y lanzamos el servidor.

```bash
./carte.sh 127.0.0.1 8081 o nohup sh carte.sh localhost 8081 > carte.err.log &
```

Para ver que esta funcionando tenermos una URL *http://localhost:8091/kettle/status/*  , tambien posee una api.
## Cluster de tres nodos

Realizamos los mismos pasos de ir a la carpeta donde esta del data-integration y lanzamos el servidor, pero esta vez tendremos la configuraciòn en un fichero xml, este fichero va a tener varias partes una para los esclavo o esclavos otro para la parte del maestro y configuraciòn.

Para especificar en qué nombre de host, interfaz o puerto se ejecuta el servidor Carte slave, debe especificar un elemento servidor de esclavo:

``` xml
<slaveserver>
  <name>slave server name</name>
  <hostname>hostname</hostname>
  <port>port-number</port>
</slaveserver>
```
Para la parte del maestro

``` xml
<slaveserver>
  <name>slave server name</name>
  <hostname>hostname</hostname>
  <port>port-number</port>
</slaveserver>
```
``` xml
<slave_config>
<!-- on a master server, the slaveserver node contains information about this Carte instance -->
    <slaveserver>
        <name>Master</name>
        <hostname>yourhostname</hostname>
        <port>9001</port>
        <username>cluster</username>
        <password>cluster</password>
        <master>Y</master>
    </slaveserver>
</slave_config>
``` 
Configuracion 
``` xml
<slave_config>
  <max_log_lines>0</max_log_lines>
  <max_log_timeout_minutes>0</max_log_timeout_minutes>
  <object_timeout_minutes>0</object_timeout_minutes>
</slave_config>
```
Una vez hemos generado el fichero de configuraciòn lanzamos el carte 
```bash
./carte.sh [nombre_fichero.xml o configuration.xml]
```


## Configuración de PDI para lanzar trabajo en remoto
1. Creamos una tranaformaciòn sencilla en este ejemplo he usado la que se vio  en el primer dia.
![ETL](https://github.com/ravamo/pdi_practice/blob/days/doc/img/2019-07-13%2020.27.58.gif)
2. Despues creamos una instancia del *Slave server*:

   1. Le he llamado cluster
   2. Ip la que se ha usado en la llamada en este caso **localhost**
   3. Puerto el que se ha usado en la llamada en este caso **8081**
   4. Username y Password : cluster / cluster

![Slave server](https://github.com/ravamo/pdi_practice/blob/days/doc/img/2019-07-13%2020.47.07.gif)
![Slave server Config ](https://github.com/ravamo/pdi_practice/blob/days/doc/img/ServerSlave.png)

3. Run Configuration creamos una nueva configuraciòn para que sea en remoto.

![Cluster Run](https://github.com/ravamo/pdi_practice/blob/days/doc/img/2019-07-13%2021.08.55.gif)
![Configuracion img ](https://github.com/ravamo/pdi_practice/blob/days/doc/img/Configuracion.png)


Una vez que hemos hecho esto podemos lanzar una trabajo y seleccionar si queremos lanzar en local o en remoto y a que cluster. Si decidimos que sea en remoto nos creara una nueva pestaña que se llama **Slave Server**

![Cluster](https://github.com/ravamo/pdi_practice/blob/days/doc/img/2019-07-13%2020.51.38.gif)

Podemos ver las ejecuciones .
![Cluster](https://github.com/ravamo/pdi_practice/blob/days/doc/img/2019-07-13%2021.09.54.gif)
### Carte con webspoon
[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/__5meQPAVT0/0.jpg)](https://www.youtube.com/watch?v=__5meQPAVT0)

# Poner Carte como servicio del sistema
Una de las cosas que hago cuando tengo un "agente" de carte en una maquina fisica es ponerlo como servicio del sistema mediante systemd (esto solo es para linux)
```bash
[Unit]
Description=PDI Carte service

[Service]
Type=simple
User=user
WorkingDirectory=/opt/data-integration
ExecStart=/opt/data-integration/carte.sk 127.0.0.1 8081 -p cluster -u cluster
ExecStop=/opt/data-integration/carte.sh 127.0.0.1 8081 -s -p cluster -u cluster

Restart=always
RestartSec=10
StandardOutput=file:/var/log/carte.out.log
StandardError=file:/var/log/carte.err.txt


[Install]
WantedBy=multi-user.target
```
