## RU001 Telemetria (Emilio)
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
- [ ] RS002: Telemetry Support - [Issue #2](../../issues/2)

----