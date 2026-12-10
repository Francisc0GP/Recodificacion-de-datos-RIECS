# RIECS-SM

**Objetivo:** Recodificar las bases de datos historicas proporcionadas por la mtra. Alma

**Responsable del codigo back-end:** ing.Francisco Javier Gonzalez Perez.

**Repositorio:** Recodificacion de datos RIECS<span style="color: #ff0000;"> (adjuntar liga)</span>

**Fecha inicio:** 04/12/2026

**fuente de datos**: Los archivos que se muestran en el script integrados en la carpeta data fueron obtenidos de la liga "<span style="color: #ffff00;">link en env</span>". (fecha 04/12/2026)

## Registro BIT-001

Fecha 4/12/2026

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
        if 'caso' in df.columns:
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

## Registro BIT-002

Fecha 07/12/2026

El pasado viernes 4/12/2026 se envio el correo solicitando la información comentada en la BIT-001. La respuesta del ing. Carter fue que debemos de hacer una lista con las solicitudes ya que por instrucciones superiores nos debemos manejar con reuniones y minutas.

**Etapa:** Exploración de bases de datos.

**Script:** 1)_Exploracion

**Situación identificada:** Aparente coincidencia en nombres de variables.

**Decisión tomada:** Se enviara un correo solicitando una respuesta sobre las agrupaciones propuestas y los diccionarios.

**Justificación:** Evitar hacer un script por archivo

**Alternativa descartada:** mergear todos los archivos para poder manejar un solo formato. Esto no es posible porque los archivos descargados no estan homologados y no contamos con un diccionario proporcionado oficialmente.

**Código implementado:**

Se creo una funcion en la que creamos unas listas donde se guardaran los archivos que corresponden a los grupos que se mencionan en la BIT-001 (2004-2009, 2010 y 2011-2020).

```python
def split_df_for_system():
    list_of_files_2004_2009 = ['2004B.csv', '2005A_1.csv', '2005B_1.csv', '2006A_1.csv', '2006B_1.csv', '2007 anual.csv', '2008A_1.csv', 
                    '2008B_1.csv', '2009A_1.csv', '2009B_1.csv']
    list_of_files_2010 = ['2010A_1.csv', '2010B_1.csv']
    list_of_files_2011_2020 = ['2011A_1.csv', '2011B_1.csv','2012A_1.csv', '2012B_1.csv', '2013A_1.csv', '2013B_1.csv', '2014A_1.csv', 
                    '2014B_1.csv', '2015A_1.csv','2015B_1.csv', '2016A_1.csv', '2016B_1.csv', '2017A_1.csv', '2017B_1.csv', '2018A_1.csv']

    dataframes_2004_2009 = []
    dataframes_2010 = []
    dataframes_2011_2020 = []

    for file in list_of_files_2004_2009:
        df = pd.read_csv(f'{os.getcwd()}/data/{file}')
        dataframes_2004_2009.append(df)

    for file in list_of_files_2010:
        df = pd.read_csv(f'{os.getcwd()}/data/{file}')
        dataframes_2010.append(df)

    for file in list_of_files_2011_2020:
        df = pd.read_csv(f'{os.getcwd()}/data/{file}')
        dataframes_2011_2020.append(df)

    return dataframes_2004_2009, dataframes_2010, dataframes_2011_2020
```

La funcion nos retorna 3 listas de df que contienen la informacion del epidemiologico. Con estas listas lo que se busca hacer es encontrar la variable sexo y ver si se llaman igual en todos los archivos que componen el grupo, esto nos servira para poder automatizar. Por esta razon creamos la siguiente funcion que nos ayudara a determinar este supuesto.

```python
def check_sex_column(data_frames_2004_2009, dataframes_2010, dataframes_2011_2020):
    dict_files_missing_sex = {}
    for df in data_frames_2004_2009:
        if 'sexo' not in df.columns:
            dict_files_missing_sex[df] = 'No contiene columna sexo'
    print('tamaño_2004_2009:', len(dict_files_missing_sex))
  
    dict_files_missing_sex = {}
    for df in dataframes_2010:
        if 'sexo' not in df.columns:
            dict_files_missing_sex[df] = 'No contiene columna sexo'
    print('tamaño_2010:', len(dict_files_missing_sex))

    dict_files_missing_sex = {}
    for df in dataframes_2011_2020:
        if 'sexo' not in df.columns:
            dict_files_missing_sex[df] = 'No contiene columna sexo'
    print('tamaño_2011_2020:', len(dict_files_missing_sex))


tamaño_2004_2009: 0
tamaño_2010: 0
tamaño_2011_2020: 0
```

De la funcion solamente obtenemos un print en el que podemos observar que todos los archivos contienen el mismo nombre de variable, pero no sabemos si los mismo valores por lo que decidimos crear la siguiente funcion para determinar si comparten los mismo valores (Segun los valores del primer archivo 2004, 2010_A, 2011_A deberian de ser <span style="color: #ff0000;">1 y 2</span>).

```python
def check_sex_values(data_frames_2004_2009, dataframes_2010, dataframes_2011_2020):
    for df in data_frames_2004_2009:
        if 'sexo' in df.columns:
            print('Valores únicos en 2004_2009:', df['sexo'].unique())

    for df in dataframes_2010:
        if 'sexo' in df.columns:
            print('Valores únicos en 2010:', df['sexo'].unique())

    for df in dataframes_2011_2020:
        if 'sexo' in df.columns:
            print('Valores únicos en 2011_2020:', df['sexo'].unique())


Valores únicos en 2004_2009: [1 2]
Valores únicos en 2004_2009: [2 1]
Valores únicos en 2004_2009: [1 2 0 5]
Valores únicos en 2004_2009: [1 2 0]
Valores únicos en 2004_2009: [1 2]
Valores únicos en 2004_2009: [1 2]
Valores únicos en 2004_2009: [2 1]
Valores únicos en 2004_2009: [2 1]
Valores únicos en 2004_2009: [1 2]
Valores únicos en 2004_2009: [1 2]

Valores únicos en 2010: [1 2]
Valores únicos en 2010: [1 2]

Valores únicos en 2011_2020: [2 1]
Valores únicos en 2011_2020: [' ' '1' 1 0 2]
Valores únicos en 2011_2020: [ 2.  1.  3.  5.  8. nan]
Valores únicos en 2011_2020: ['1' '2' ' ' '8' '0' nan]
Valores únicos en 2011_2020: [1 2 0]
Valores únicos en 2011_2020: [ 2.  1.  0. nan]
Valores únicos en 2011_2020: [1 2 0]
Valores únicos en 2011_2020: [ 2.  1.  0. nan]
Valores únicos en 2011_2020: [ 1.  2.  0.  3. 13. 27. nan]
Valores únicos en 2011_2020: [1.0 2.0 nan 0.0 '1' '2' '0' ' ']
Valores únicos en 2011_2020: [ 1.  2.  0. nan]
Valores únicos en 2011_2020: [ 1.  2.  0. nan]
Valores únicos en 2011_2020: ['1' '2' nan '0' ' ' '13']
Valores únicos en 2011_2020: ['2' '1' ' ' '6' '0' 2 1 0]
Valores únicos en 2011_2020: ['1' '2' ' ' '0' nan]
```

El resultado de la funcion que nos ayuda a ver los valores internos de esta variable sexo nos cofirma que hay discrepancia en cuanto a los valores que tienen.  Para finalizar esta BIT-002 lo que se realzia es enlistar lo que necesitamos para continuar con una fase de desarrollo pero priemro necesitamos corroborar que las agrupaciones son las que se mencionas, asi reduciriamos bastante el tiempo de entrega.

* Archivos faltantes (2018 segundo periodo en adelante)
* Contruir la variable <span style="color: rgb(255, 153, 0);">caso</span> para los archivos <span style="color: rgb(255, 0, 0);">2004B, 2005B_1, 2006A_1</span>
* Confirmar la agrupacion segun el archivo <span style="color: #ff0000;">Drogas 2004-2026_ Formato EI (002)</span>
* Preguntar sobre las diferencias entre los valores de las variables.
* Preguntar sobre si los valores en diccionario de un archivo son los mismos para todo el grupo.
* Preguntar si todos los folios son unicos o existe la posibilidad de que los duplicados si representen el mismo caso.
* Existen dos variables que al parecer hacen referencia al folio. Preguntar si estas dos variables en conjunto son la variable Folio ya que en una exploracion manual los vacios de una variable se encuentran en la otra variable.

## Registro BIT-003

08/12/2026 y 09/12/2026

Segun la reunion de ayer con la Mtra. Alma la recomendacion para no decir la instruccion es que debemos de trabajar archivo por archivo, tambien la Mtra nos confirmo basicamente que el formato de entrevista inicial se puede manejar como un diccionario (sin nombre de la variable). Mi recomendacion al Ing. Carter fue que debemos de realizar una minuta confirmando todo lo que nos menciono ayer para poder justificar nuestras decisiones y el tiempo que le debemos de dedicar.

Comenzamos con la instruccion de trabajar archivo por archivo, se comenzara por los formatos mas antiguos hasta llegar al 3.0.

**Etapa:** Desarrollo de limpieza

**Script:** 2)_F1_2004

**Situación identificada:** Manejo de variables

1. La variable de referencia a <span style="color: #ff0000;">escolaridad </span>(escolar, escolar2, escolar1) no se conoce como se trasforma para los reportes. (Solicitar información)
2. La variable de referencia a <span style="color: #ff0000;">ocupacion </span>(ocupa2, ocupa1, ocupaci) no se conoce como se transforma para los reportes. (Solicitar información). Ocupaci parece ser una variable compuesta que tiene valores parecidos a los que se reportan.
3. ![1796755785714](image/Bitacora/1796755785714.png)  Se desconoce el significado de estas variables. (Solicitar informacion)
4. <span style="color: #ff0000;">tab1ec</span>, <span style="color: #ff0000;">tab2ec</span> valor numero que se desconoce su significado. (Solicitar informacion)
5. Al parecer no estan las variables de edad de consumo desde mariguana.
6. No se encontro Abstinencia para ninguna sustancia, (Solicitar informacion)
7. No se encontro Formas de Administracion para ninguna sustancia. (Solicitar informacion)
8. No se encontro Frecuencia para ninguna sustancia. (Solicitar informacion)
9. No se encontro Uso combinado de drogas. (Solicitar informacion)
10. No se encontro Ultimo mes para las sustancias, sin embargo al parecer hay variables que tienen el sufijo um que parece hacer referencia a las sustancias pero no estan completas. (Solicitar informacion)
11. No se encontro Ultimo Año. (Preguntar como se construye)

**Decisión tomada:** Las variables se han trabajado con base en el diccionario de datos segun el formato de entrevista y confirmando con el archivo .sav

**Justificación:** **Instrucciones superiores.**

**Alternativa descartada:**Rescatar la informacion y tratar de homologar los sistemas para solo trabajar 3 archivos grandes.

**Código implementado:**
