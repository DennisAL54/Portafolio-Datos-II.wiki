# External Storage Structure
* Los dispositivos de almacenamiento en computadores son tipicamente clasificados en primario (o memoria principal) y secundario (o memoria periferica)
* Almacenamiento primario usalmente se refiere a RAM
* Secundario se refiere a discos duros, SDD, USB, etc
¿Cuale es la diferencia entre el almacenamiento primario y secundario?

## Hard Disk Drive
* Conocido como disco duro, abreviado como HDD
* No es volatil
* Guarda los datos en platos rigidos de superficie magnetica que rotan rapidamente
* Es una superficie sellada que contiene un numero de platos en fila
* Cabezas de busqueda/escritura son posicionados encima de cada plato
* Los discos duros son referidos como dispositivos de almacenamiento de acceso directo
* Lo que significa que le toma el mismo tiempo accesar cualquier grabado en un archivo
* Comparese con una cinta
### Los platos
* Los platos son discos circulares metalicos montados dentro de un disco duro
* Estan montados en una pila, acoplados a un motor para crear mas espacio
* Hechos de aluminio o extractos de vidrio
* Cubiertos en una capa de oxido ferrico o aleacion de cobalto
### Pistas
* Cada plato esta dividido en miles de circulos concentricos
* Estas pistas se parecen a los anillos anuales de un arbol
* Toda la informacion es guardada en las pistas
* La pista exterior es la cero
* Cada pista puede guardar grandes cantidades de datos, contados en hasta miles de bytes
* Hay pistas en ambos lados del plato
### Sectores
* Cada pista esta dividida en pequeñas unidades llamadas sectores
* Es la unidad basica de almacenamiento de datos en un HDD
* Una pista esta dividida en miles de sectores, cada sector puede almacenar mas de 512 bytes
* Algunos bytes adicionales son necesarios para mantener las estructuras de control y la deteccion y correccion de errores
* Los sectores son agrupados en clusters
* La lineas de interseccion permiten detectar el inicio y fin del sector
### Cabezales de lectura/escritura
* Interface entre el campo magnetico donde los datos son almacenados y los componentes electronicos del disco duro
* Convierte los bits en pulsos magneticos cuando debe ser guardado en el plato
* Realiza el proceso inverso a leer informacion del disco
### Metodo del cilindro
* Si el plato tiene 200 pistas en cada lado, el disco tiene 200 cilindros
* Cada plato tiene 2 lados
* Si el disco tiene 11 platos. las superficies se nombran del 0 al 19
### Metodo del sector
* Cada pista esta dividida en sectores cada sector tiene un espacio de almacenamiento fijo
* La direccion del registro es la del sector
## Tiempo de Acceso al Disco
### Para un cabezal movil
* Se calcula como:
  + Tiempo de acceso = Tiempo de posicionamiento + Tiempo de activacion de cabezal + Delay Rotacional + Tiempo de transferencia
### Para una cabeza en movimiento
* Hay una cabeza por pila
* Se calcula como:
  + Tiempo de acceso = Tiempo de activacion + Delay Rotacional (Seleccion de sector) + Tiempo de transferencia
### Tipos
* IDE, o Integrated Drive Electronics. Se usaba este termino para diferenciar una nueva tecnologia de discos duros
* Las especificaciones incluian interfaz ATA. Que significa Advanced Technology Attatchment
* Cuando el Serial ATA (SATA) fue introducido, el viejo termino ATA fue cambiado por PATA (parallel ATA)
* El termino IDE es ahora obsoleto
* SCSI(Small Computer System Interface) es un set estandar para conectar una computadora a algun dispositivo
* La version actual de SCSI es SAS(Serial Attached SCSI) la cual es una version serial del SCIS y sigue en uso
## Disk Array
* Data Striping:
  + Tecnica para dividir logicamente data secuencial
* Mirroring
  + Replicacion de volumenes logicos de disco en separacion de HDD fisico en tiempo real para asegurar la viabilidad continua
### Bit de pariedad/Check
* Bit de pariedad par: 1 si el numero de unos en los bits de un string dado es inpar
* Bit de pariedad inpar: 1 si el numero de unos es par
### RAID 0
* Arreglo redundante de discos poco costosos
* Striping de nivel de bloqueo
* No hay pariedad
* No hay mirroring
* No hay redundancia
* Mejora de rendimiento
* Espacio adicional
* Sin tolerancia de fallos
* Si un disco falla, todo el arreglo es destruido
* Acceso paralelo
* Minimo 2 discos
### RAID 1
* Mirroring
* No hay pariedad
* No hay striping
* Los datos estan escritos identicamente en 2 dispositivos
* Al menos 2 discos
* Redundancia
### RAID 2
* No son comunmente usados en practica
* Existe la implementacion
* Striping a nivel de bits
* Todas las rotaciones de los discos son sincronizados
* El bit de pariedad es calculado a travez de un set de bits correspondiente y guardado en al menos un dispositivo de pariedad
### RAID 3
* Striping a nivel de bits
* Pariedad dedicada
* Todas las rotaciones de discos estan sincronizadas
* La pariedad se calcula a travez de un set de bytes correspondiente y almacenado en un dispositivo de pariedad dedicado
* No se usa en practica comunmente
* Existe la implementacion
### RAID 4
* Striping a nivel de bloqueo
* Pariedad dedicada
* Equivalente a RAID 5 con la diferencia que la pariedad esta guardada en un solo dispositivo
* Los archivos estan distribuidos entre dispositivos
* Cada dispositivo opera independientemente
* I/O requests pueden ser realizadas en paralelo
### RAID 5
* Striping a nivel de bloqueo
* Pariedad distribuida
* Provee tolerancia a fallas incluso si dos discos fallan
* Distribuye la pariedad y la data a traves de todos los dispositivos
* El array no es destruido por un solo fallo
* Requiere al menos dos discos
* Buen rendimiento, buena redundancia
* Lee rapido, escribe lento
* Numero total de espacio disponible es: (numero de Drives - 1)*tamaño del drive mas pequeño
* Entre mas se usen los dispositivos mas eficiente se vuelve su espacio, sin perder redundancia
* El arreglo puede sobrevivir sin dispositivos, pero es lento, los datos deben reconstruirse durante el proceso
* Usa XOR para reconstruir datos y crear strings de pariedad
* ¿Como se pueden reconstruir los discos perdidos?
  + Aplique XOR a los bloques restantes
### RAID 6
