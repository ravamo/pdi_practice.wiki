# Cluster

Si desea acelerar el procesamiento de sus transformaciones, considere configurar un clúster con Carte. Un clúster Carte consta de dos o más servidores Carte esclavos y un servidor maestro. Cuando ejecuta una transformación, las diferentes partes de la misma se distribuyen entre los nodos del servidor esclavo Carte para su procesamiento, mientras que el nodo del servidor maestro Carte realiza un seguimiento del progreso.

Aquí hay dos tipos:
1. **Static Carte cluster**: tiene un esquema fijo que especifica un nodo maestro y dos o más nodos esclavos. En un clúster estático, especifica los nodos en un clúster en tiempo de diseño, antes de ejecutar la transformación o el trabajo.

2. **Dynamic Carte Cluster**: 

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
