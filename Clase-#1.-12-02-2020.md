## Memory Management

* El sistema operativo es software, está por encima del hardware
* Funciones principales (Nivel Superior)
  + Provee un API para desarrolladores que abstrae los recursos
  + Maneja todos los recursos de la máquina
  + Manejo de procesos
  + Manejo de memoria
  + Manejo de archivos y disco
  + Manejo de I/O
* Han habido varios esquemas o aproximaciones a cómo manejar apropiadamente la memoria
  + Estos esquemas han sido cambiados o evolucionados para cumplir con requerimientos más estrictos, relacionados con multiprogramación
  + Ha evolucionado desde nada de manejo hasta el concepto actual
* La RAM es un recurso sumamente valioso
* Incluso si es más barato y más disponible que antes
* A la parte del sistema operativo que maneja la memoria se le conoce como "Manejador de memoria"
* No hay separación de la memoria física
* Con el tiempo se hicieron nuevos esquemas para el manejo de la memoria
  + Asignar espacios: Cada programa obtiene su sección de memoria asignada a él y solo a él
    + Registros límite y base
    + Relocación Dinámica
    + Cambios (swapping) para multiprogramación