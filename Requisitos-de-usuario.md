### RU 001:Soporte textual.
 
 Crear la herramienta soporte anotaciones textuales a los elementos de código (e.g., “hay que cambiar esta clase, este método, porque ...”, “este atributo propaga cambios porque ...”).

### RU 002:Agregar columna de anotaciones.

Se agrega una columna a la tabla donde se manejan las marcas, donde las anotaciones de cada 
clase o método se pueden insertar como texto.

### RU 003:rear tipo "Annotation"

Las anotaciones se exportan en el registro de acciones del usuario, con acción de tipo 
“Annotation”. Se agrega una columna “comentario” al CSV exportado para esto.

----

## RU004 Telemetria (Emilio)
### Description
> * Se requiere mantener un registro del proceso de locación de concepto, y analysis de impacto, y propagación de cambio. Se registran:
>  - el tiempo como timestamp (dia y hora) 
>  - la fase del proceso (CL: Concept Location, IA: Impact Analisis) 
>  - la acción tomada (e.g. cual marca se usa: Located, Propagating, Changed, Unchanged, etc) 
>  - cual entidad (clase, metodo, variable) fue marcada. 
>
> * Al terminar el proceso de cambio, se exporta el registro de acciones como un archivo local de formato CSV, con columnas: tiempo, fase, acción, entidad de código. 
>
> * La herramienta soporta un “replay” básico de estos archivos exportados: la herramienta lee un archivo, y muestra las acciones en una tabla, ordenada por el tiempo. 

### Priority
High

### Users
Developers

### Source
Teacher/Customer

### Usage

### Software Requirements
 - [ ] RS°002: Telemetry Support - [Issue #2](../../issues/2)

-----