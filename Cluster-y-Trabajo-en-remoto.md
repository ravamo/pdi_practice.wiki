# Cluster

Si desea acelerar el procesamiento de sus transformaciones, considere configurar un clúster con Carte. Un clúster Carte consta de dos o más servidores Carte esclavos y un servidor maestro. Cuando ejecuta una transformación, las diferentes partes de la misma se distribuyen entre los nodos del servidor esclavo Carte para su procesamiento, mientras que el nodo del servidor maestro Carte realiza un seguimiento del progreso.

Aquí hay dos tipos:
1. **Static Carte cluster**: tiene un esquema fijo que especifica un nodo maestro y dos o más nodos esclavos. En un clúster estático, especifica los nodos en un clúster en tiempo de diseño, antes de ejecutar la transformación o el trabajo.

## Singel Node (Trabajo en remoto)

## Cluster de tres nodos