# RIECS-SM

**Objetivo:** Recodificar las bases de datos historicas proporcionadas por la mtra. Alma

**Responsable del codigo back-end:** ing.Francisco Javier Gonzalez Perez.

**Repositorio:** Recodificacion de datos RIECS<span style="color: #ff0000;"> (adjuntar liga)</span>

**Fecha inicio:** 04/12/2026

**fuente de datos**: Los archivos que se muestran en el script integrados en la carpeta data fueron obtenidos de la liga "[drive.google.com/drive/folders/1nXx_RygsvRdcyNzK5tWJ9-qvcU8tho_0](https://drive.google.com/drive/folders/1nXx_RygsvRdcyNzK5tWJ9-qvcU8tho_0)". (fecha 04/12/2026)

## Registro BIT-001

**Etapa:** Exploración de bases de datos.

**Script:** 1)_Exploracion

**Situación identificada:** Los archivos <span style="color: #ff0000;">2004B.csv, 2005B_1.csv, 2006A_1.csv.csv</span> no contienen la variable `Caso`

**Decisión tomada:** Se enviara por correo la situacion de estos archivos tambien mencionando que faltan los archivos hasta 2026. Segun el correo recibido el dia 26/11/2026 por parte del ing. Carter (<span style="color: #ff0000;">Drogas 2004-2026_ Formato EI (002</span> ) interpreto que tanto las variables como los valores deberian de manejar el mismo formato, de igual forma esta supocision se enviara para confirmar.

**Justificación:** Evitar realizar un script por archivo y poder agilizar el tiempo de desarrollo

**Alternativa descartada:** mergear todos los archivos para poder manejar un solo formato. Esto no es posible porque los archivos descargados no estan homologados y no contamos con un diccionario proporcionado oficialmente.

**Código implementado:**

Se creo una funcion para poder determinar si se encuentra la variable `Caso`.

```python
def check_caso_column(data_frames, list_of_files):
    dict_files_complete = {}
    count = 0
    for df in data_frames:
        if 'caso' in df.columns or 'Caso' in df.columns or 'CASO' in df.columns:
            dict_files_complete[list_of_files[count]] = df
        else:
            print('No contiene', list_of_files[count])
        count += 1
    return dict_files_complete
```

Como resultado de la ejecución de la función `main()`, se identificaron cuatro archivos en los que no se encuentra la variable `Caso` bajo ninguna de las denominaciones contempladas. Como resultado de la ejecución de la función `main()`, se identificaron cuatro archivos en los que no se encuentra la variable `Caso` bajo ninguna de las denominaciones contempladas.

```Python
No contiene 2004B.csv
No contiene 2005B_1.csv
No contiene 2006A_1.csv
```

Estos son los archivos que no contienen la variable Caso.

Para finalizar se envio el correo al ing. Carter para que pueda realizar las actividades necesarias para poder obtener una respuesta.
