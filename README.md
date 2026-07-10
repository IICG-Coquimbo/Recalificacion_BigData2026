# Examen de Recalificación -- 10/07/2026
**Curso:** [Big data para la toma de decisiones]  
**Profesora:** Vannessa Duarte

---

##  Resultados de Aprendizaje Assigned

> Al finalizar este proyecto, el estudiante será capaz de demostrar las siguientes competencias críticas en el ámbito de la Ingeniería y Analítica de Datos:
>
> 1. **Generar conocimiento explícito** en base al almacenamiento de grandes volúmenes de datos, a través del análisis de contextos y tendencias organizacionales.
> 2. **Evaluar los problemas asociados** al procesamiento y análisis de grandes volúmenes de datos, en la búsqueda de información relevante para la organización.
> 3. **Proponer modelos, algoritmos y herramientas** para el procesamiento y análisis de grandes volúmenes de datos.
> 4. **Evaluar el razonamiento o el resultado** de éste cuando la evidencia lo requiere, para ajustar subjetividades en la toma de decisiones.

---
##  Instrucciones Generales de Entrega y Evaluación

Lea con estricta atención las siguientes pautas operativas y de control de calidad para el desarrollo de la prueba:

### 1. Clonar el Repositorio de Recalificación
El repositorio asignado contiene una carpeta estructurada con el examen base y el *scraper* original utilizado para la ingesta y almacenamiento de datos. Para iniciar, ejecute los siguientes comandos en su terminal:

```bash
# Clonar el repositorio oficial de recalificación
git clone [URL_DEL_REPOSITORIO_DE_RECALIFICACION]

# Entrar al directorio del proyecto
cd [NOMBRE_DE_LA_CARPETA_DEL_REPOSITORIO]
```
***El examen contine un caso, lealo cuidosamente, las últimas dos preguntas corresponden a responder directamente al problema del caso según el nivel que le corresponda. Para llegar a eso, deberá tener listo las partes anteriores.***
### 2. Tiempo Límite y Entrega en Nueva Rama (Branch)
Dispone de exactamente 90 minutos para terminar el caso y subir su respuesta. La entrega se debe realizar subiendo sus cambios a una rama nueva del repositorio utilizando los comandos correspondientes:
```bash
# 1. Crear y cambiarse a una rama nueva con su nombre/apellido
git checkout -b examen-recalificacion-SU-NOMBRE

# 2. Añadir los archivos modificados después de resolver el examen
git add .

# 3. Confirmar los cambios con un mensaje descriptivo
git commit -m "Solución de examen de recalificación - [Su Nombre]"

# 4. Subir la nueva rama al repositorio remoto
git push origin examen-recalificacion-SU-NOMBRE
```

### 3. Restricción Estricta del Uso de Inteligencia Artificial
* Prohibición General: Queda estrictamente prohibido el uso de cualquier herramienta de Inteligencia Artificial para la solución del examen. El uso no autorizado será penalizado de inmediato con la nota mínima.
* Excepción Única: Las herramientas de IA solo podrán utilizarse con el fin exclusivo de generar algún gráfico adicional. Para hacer uso de esta excepción, es obligatorio notificar previamente a la docente para contar con su autorización.

### 4. Disponibilidad de Comandos y Sintaxis
Todos los comandos requeridos son proporcionados dentro de la evaluación, por lo que no se requiere más que su conocimiento lógico y técnico para utilizarlos correctamente.

### 5. Guía de Modificaciones Internas en el Código
Dentro de las celdas del archivo del examen, encontrará las instrucciones específicas con los cambios de código solicitados. Lea cuidadosamente lo necesario antes de realizar cualquier modificación.

---

# Caso de Negocio: "Café & Hojas" – Optimizando el Catálogo Híbrido

1. El Contexto y el Modelo de Negocio
"Café & Hojas" es una cadena de librerías medianamente consolidada con 15 tiendas físicas y una plataforma de comercio electrónico en pleno crecimiento. Su modelo de negocio es híbrido: venden libros físicos (tapas duras, rústicas, ediciones de bolsillo) y también han incorporado la venta de licencias digitales (E-books) y audiolibros. Además, cuentan con un sistema de fidelización de clientes (Club de Lectores) donde capturan datos de compra y opiniones.

2. La Problemática Actual
A pesar de que las ventas globales han aumentado un 12% el último año, el Comité Ejecutivo ha detectado tres problemas críticos que están dañando los márgenes de ganancia:

Inmovilizado en Góndola (Inventario Muerto): Las tiendas físicas están saturadas de títulos que no se venden. Los encargados compran novedades basándose en "intuición" o el renombre del autor, pero muchos de esos libros pasan meses acumulando polvo, generando costos de almacenamiento.

Fuga de Clientes por Mal Rating: La plataforma web muestra que ciertos formatos (especialmente algunos E-books mal maquetados o audiolibros con narración de baja calidad) tienen calificaciones menores a 3 estrellas. Los clientes que compran estos productos no vuelven a la tienda.

Guerra de Precios Sin Margen: Para competir con gigantes como Amazon, el equipo de marketing ha estado aplicando descuentos agresivos en la gama "Premium" (libros de nicho o arte de más de £40/€40), reduciendo el margen de ganancia a casi cero, mientras que los libros "Económicos" (< £15/€15) están siendo ignorados a pesar de tener un alto volumen de interacciones en redes sociales.

A partir de este escenario, los directivos necesitan responder preguntas clave para tomar decisiones. 
A. Resolver el Inventario Muerto y la Gestión de Góndola
B. Resolver los libros con Mal Rating
C. Para resolver la Estrategia de Precios y Formatos

Sin embargo, con esto no se puede tomar decisiones y se requiere la ayuda de un analista, por lo que se pide que ustedes propogan indicadores de acuerdo al nivel que les corresponda y el storytelling de acuerdo a los KPI

---
# Criterios de evaluación

1. Aplicación de las etiquetas desde el problema grupal seleccionado basado en criterio técnico de la pregunta de investigación
2. Aplicar técnicas de limpieza de datos a través de la identificación de valores nulos, registros duplicados y fuera de formato
3. Justifica los indicadores de negocio propuestos con respecto a los resultados obtenidos del EDA de acuerdo a las variables individuales y su combinación por nivel estratégico, táctico y operacional (Al menos 3 indicadores por nivel, según corresponda)



