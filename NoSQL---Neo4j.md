
# Neo4j

Neo4j es una base de datos NoSQL orientada a grafos, básicamente la información se guarda utilizando estructuras en grafos las cuales están formadas por nodos y aristas. En Neo4j existen dos arquitecturas:

**High Available Cluster:** Es un tipo de arquitectura trata de garantizar al máximo la accesibilidad a los datos, aunque varios nodos caigan.

**Casual Cluster:** Su principal objetivo es dotar de una mayor escalabilidad a la base de datos y una mayor eficiencia de las operaciones de lectura mediante la deslocalización de los nodos, que pueden estar distribuidos en diferentes espacios geográficos. 

### High Available Cluster
Esta arquitectura está compuesta por una instancia principal (máster) y cero o más instancias secundarias (slave). Todas estas tienen una copia completa de toda la base de datos creada con Neo4j. Todas las instancias se comunican constantemente con el resto para coordinarse y conocer su estado. Las lecturas se pueden hacer sobre cualquier instancia, lo cual garantiza la accesibilidad. Si en caso suceda la instancia principal deje de estar operativa el resto de las instancias votan para determinar cuál va a ser, de entre ellas, la nueva instancia principal.

### Casual Cluster
En esta arquitectura existen dos tipos de componentes:

* **Core Servers. -** Su objetivo es salvaguardar los datos, siguiendo el protocolo Raft, en la cual la escritura de datos recibida por parte de una aplicación cliente se propaga desde un Core Server al resto, y se considera exitosa si, al menos, la mitad más uno de los Core Servers la ha efectuado con éxito.

* **Read replicas. -** El cometido de estas réplicas es el de escalar la carga de trabajo de las operaciones de lectura. Contienen réplicas de los datos almacenados en los Core Servers, y pueden recibir peticiones de lectura por parte de los clientes.

## Casual Consistency
la arquitectura garantiza que un cliente que haya efectuado determinadas operaciones de escritura, al realizar una operación de lectura este mismo cliente vea siempre los datos que el mismo ha escrito, las cuales podrá “presentar” como parámetro en subsecuentes transacciones.

## Modelo de datos
1. **Nodos**, que representan entidades con un concepto de identidad único.
1. **Relaciones**, que representan conexiones o interacciones entre los diferentes nodos.





