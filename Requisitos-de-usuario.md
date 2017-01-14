### RU 001:Soporte textual.
 
 Crear la herramienta soporte anotaciones textuales a los elementos de código (e.g., “hay que cambiar esta clase, este método, porque ...”, “este atributo propaga cambios porque ...”).

### RU 002:Agregar columna de anotaciones.

Se agrega una columna a la tabla donde se manejan las marcas, donde las anotaciones de cada 
clase o método se pueden insertar como texto.

### RU 003:rear tipo "Annotation"

Las anotaciones se exportan en el registro de acciones del usuario, con acción de tipo 
“Annotation”. Se agrega una columna “comentario” al CSV exportado para esto.

## [[RU004: Telemetria (Emilio)|RU004:-Telemetria-(Emilio)]]

### RU 005: Agregar registro de acciones a repositorio git.

El archivo de registro de acciones debe ser agregado al repositorio git en una carpeta llamada ".jRipples". Debe existir un archivo de registro de acciones por cada session.

### RU 006: Exportar anotaciones y marcas del proceso de cambio.

Se debe poder exportar las anotaciones y las marcas del proceso de cambio, en forma de comentarios en el código fuente. Estos comentarios deben ubicarse al final de los archivos.

### RU 007: Hacer commits locales con git.
Se debe poder hacer commits locales con git, al finalizar una fase del proceso de cambio. En el mensaje de los commits debe incluirse la fase finalizada y el issue relacionado.