# Sesión 18: El Data Warehouse y El Data Lake

## Guía del Taller SBD-18: Operación "Estructura del Pantano"

**Unidad Didáctica 3**. Gestión y almacenamiento de datos. Búsqueda de respuestas en grandes conjuntos de datos.

**3.1. Sistemas de gestión y almacenamiento Big Data**: HDFS, NoSQL y Arquitecturas de almacenamiento distribuido.

**Resultado de Aprendizaje RA3**, el alumno debe ser capaz de gestionar y almacenar datos facilitando la búsqueda de respuestas en grandes conjuntos de datos.

**Criterios de Evaluación**

a) Extraer y almacenar datos de diversas fuentes para distintos escenarios.

d) Desarrollar sistemas de gestión, almacenamiento y procesamiento de manera eficiente y segura.

**Modo de Entrega**

Al finalizar la sesión (máx.: 21:10), **cada pareja** (cada miembro de la pareja) deberá subir a la plataforma un archivo comprimido **SBD18\_Apellido\_Nombre.zip** que contenga:

1. **Bitácora de Comandos**. Un archivo .txt o .md con todos los comandos ejecutados y una breve explicación de "por qué" se hizo así.  
2. **Pruebas de Vuelo**. Capturas de pantalla de la terminal mostrando el árbol de directorios final (*hdfs dfs \-ls \-R /cloud\_data\_corp*) y el error de permisos del Reto 2\.

## Rúbrica de Evaluación (Sesión 18\)

| Criterio | Excelente (10) | Adecuado (7) | En desarrollo (4) |
| ----- | ----- | ----- | ----- |
| **Estructura HDFS** | Crea las capas correctamente y justifica su uso. | Crea las capas pero no argumenta bien la separación. | Estructura incompleta o desordenada. |
| **Seguridad y Permisos** | Implementa permisos específicos y demuestra la restricción. | Implementa permisos pero hay errores en los grupos. | No cambia permisos o usa 777 (peligroso). |
| **Lógica de Ingesta** | Identifica el dato corrupto y lo aísla con metadatos. | Ingiere los datos pero no documenta la cuarentena. | Mezcla datos corruptos con los limpios. |
| **Documentación** | Bitácora impecable, comandos trazables y capturas claras. | Documentación básica pero suficiente. | Entrega desorganizada o faltan capturas. |

# 1\. Introducción y Contexto de la Misión

La empresa **CloudData Corp** ha decidido migrar toda su infraestructura a un Data Lake sobre Hadoop. Sin embargo, su anterior equipo de TI dejó los datos en un caos absoluto. Nuestra misión técnica es establecer las bases de un almacenamiento líquido pero organizado, evitando que el lago se convierta en un pantano inaccesible.

Fíjate que no solo vamos a crear carpetas; vamos a diseñar una arquitectura de capas inmutable que soporte el futuro procesamiento con Spark y la gobernanza del dato.

Trabajo en parejas.

# 2\. Infiltración y Despliegue: Tres Retos

Trabajarás sobre el clúster Hadoop desplegado en la sesión anterior. Cada reto debe ser documentado con el comando utilizado y el resultado obtenido.

## Reto 1: La Arquitectura de Capas

El primer paso es crear el "esqueleto" del Data Lake. Siguiendo las mejores prácticas de la industria, debemos implementar una estructura de tres niveles.

**Tarea**. Crear en HDFS una raíz de proyecto llamada /cloud\_data\_corp/ y, bajo ella, tres directorios:

1. l**anding\_raw**. Para datos en bruto, inmutables y sin procesar.  
2. **silver\_cleaned**. Para datos que han pasado un primer filtro de formato.  
3. **gold\_curated**. Para datos listos para el consumo de negocio.

**Comando clave**: hdfs dfs \-mkdir \-p.

**Punto Crítico**. Debes explicar por qué no permitiremos que los usuarios finales (analistas) escriban directamente en landing\_raw.

## Reto 2: El Perímetro de Seguridad

Un Data Lake abierto es un peligro. Necesitamos simular que existen dos tipos de usuarios en la empresa: el Data Engineer (nosotros) y el Data Analyst.

**Tarea**. Ajustar los permisos de los directorios creados:

1. **landing\_raw**. Solo el usuario hdfs (o el propietario) puede escribir. Los demás solo leen.  
2. **gold\_curated**. El grupo analistas debe tener permiso de lectura y ejecución, pero jamás de borrado.

**Comandos clave**: hdfs dfs \-chmod y hdfs dfs \-chown.

**Escenario**. Simular que un analista intenta borrar un archivo en gold y verificar que el sistema le deniega el permiso.

## Reto 3: Ingesta de Emergencia y Cuarentena

Han llegado tres archivos al servidor de la empresa: ventas\_ok.csv, logs\_server.json y datos\_corruptos.bin.

**Tarea**. Realizar la ingesta manual de estos archivos.

1. Mover los archivos "buenos" a la capa landing\_raw.  
2. Crear una carpeta especial llamada /quarantine/ para el archivo corrupto.  
3. Generar una "etiqueta" (archivo de texto simple) que acompañe al archivo corrupto explicando por qué no ha entrado en el flujo principal.

**Comando clave**: hdfs dfs \-put.

**Lógica**. Aquí evaluamos la capacidad de decisión: ¿Por qué este archivo es basura y este no?

# Anexo: *Cheat Sheet* de Permisos HDFS vs Linux

Para superar el **Reto 2**, ten siempre a mano esta tabla. Recuerda que en HDFS los comandos son casi idénticos a Linux, pero siempre precedidos por hdfs dfs.

## 1\. El significado de los números (Notación Octal)

Cada dígito representa un nivel: **\[Propietario\]\[Grupo\]\[Otros\]**

* **7 (rwx)**. Control total (Leer, Escribir, Ejecutar/Entrar).  
* **5 (r-x)**. Solo lectura y entrar en la carpeta (Ideal para analistas).  
* **4 (r--)**. Solo lectura (No pueden listar archivos si es una carpeta).  
* **0 (---)**. Acceso denegado.

## 2\. Comandos de Supervivencia

| Acción | Comando HDFS | Ejemplo |
| ----- | :---: | ----- |
| **Cambiar Dueño** | chown | hdfs dfs \-chown user:group /path |
| **Cambiar Permisos** | chmod | hdfs dfs \-chmod 750 /cloud\_data\_corp/gold |
| **Ver Estado** | ls \-d | hdfs dfs \-ls \-d /cloud\_data\_corp/gold |

| En HDFS, si quieres que alguien pueda ver el contenido de una subcarpeta, debe tener al menos permiso de ejecución (x) en todas las carpetas superiores del árbol. Si no, recibirá un "*Permission Denied*" aunque tenga permisos en la carpeta final. |
| :---- |

