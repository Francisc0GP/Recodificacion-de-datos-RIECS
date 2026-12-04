# **Recodificacion de datos RIECS**

## 1. Antecedentes

Como parte del proceso de digitalización y sistematización de la información institucional de Centros de Integración Juvenil (CIJ), se desarrolló un proceso de extracción, transformación y carga (ETL) orientado a la integración de información en el sistema RIECS-SM.

La implementación inicial contempló una estructura de procesamiento de datos acorde con los requerimientos y criterios metodológicos definidos para el nuevo sistema. No obstante, derivado de una reorientación de las prioridades institucionales, se estableció la necesidad de preservar los criterios metodológicos utilizados históricamente para la generación y presentación de información institucional.

En este contexto, surge la necesidad de realizar un proceso de homologación y recodificación de las bases de datos históricas, con la finalidad de adecuar su estructura y contenido a los requerimientos del RIECS-SM, procurando conservar el significado original de la información y los criterios metodológicos bajo los cuales fue generada.

## 2. Justificación

La integración de información histórica al RIECS-SM requiere identificar las correspondencias existentes entre las estructuras de datos de origen y destino, considerando las diferencias en la definición, clasificación, codificación y agrupación de las variables.

Las fuentes de información histórica se encuentran almacenadas en archivos de formato `.sav`, cuya interpretación presenta limitaciones derivadas de la insuficiencia de documentación técnica y metodológica disponible, así como de posibles inconsistencias en los registros de origen.

Estas condiciones hacen necesario establecer un procedimiento de homologación documentado, reproducible y auditable, que permita identificar las transformaciones realizadas, sus fundamentos y las limitaciones asociadas a cada una de ellas.

El presente repositorio constituye tanto el soporte técnico del procesamiento de la información como el registro documental de los criterios, procedimientos, hallazgos y decisiones involucrados en su ejecución.

## 3. Objetivo General

Homologar y recodificar la información contenida en las bases de datos históricas de CIJ para su adecuación a la estructura del RIECS-SM, procurando preservar los criterios metodológicos de origen y garantizar la trazabilidad, transparencia y reproducibilidad de las transformaciones realizadas.

## 4. Alcance y delimitación del proceso

El proceso comprende la identificación, análisis, transformación y adecuación estructural de la información histórica conforme a los requerimientos del RIECS-SM.

La homologación no tiene como propósito modificar retrospectivamente la metodología de generación de la información, reconstruir datos cuya interpretación no pueda sustentarse documentalmente ni subsanar inconsistencias de origen mediante supuestos no validados.

Cuando no sea posible establecer una correspondencia inequívoca entre las variables o categorías de origen y destino, dicha situación deberá documentarse y, cuando corresponda, someterse a validación por parte de las instancias responsables de la definición metodológica.

La adecuación técnica de la información no constituye, por sí misma, una validación de su calidad, exactitud, integridad o consistencia metodológica de origen.

## 5. Principios metodológicos de homologación

El proceso se regirá por los siguientes principios:

* **Preservación de la información de origen:** evitar modificaciones que alteren injustificadamente el significado original de los datos.
* **Trazabilidad:** documentar las transformaciones, equivalencias y criterios aplicados durante el procedimiento.
* **Reproducibilidad:** garantizar que las transformaciones puedan ejecutarse neuvamente bajo las mismas condiciones.
* **Sustento documental:** fundamentar las recodificaciones en la información técnica y metodológica disponible.
* **No inferencia injustificada:** evitar la asignación de valores o categorías cuya equivalencai no pueda establecerse de manera objetiva.
* **Transparencia**: registrar las inconsistencias, ambiguedades y limitaciones identificadas.
* **Validacion metodológica:** distinguir las decisiones de implementación técnica de aquellas que requieren autorización o validación institucional.
