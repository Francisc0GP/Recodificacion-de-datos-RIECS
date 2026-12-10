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

```python
def Read_data():
    df = pd.read_csv(f'{os.getcwd()}/data/2004B.csv')
    print(f'Tamaño del DataFrame: {df.shape}')
    return df

def Explore_data(df):
    print(f'Suma de valores nulos en folio: {df["folio"].isna().sum()}, Valores Duplicados: {df["folio"].duplicated().sum()}')
    print(f'Suma de valores nulos en fuente: {df["fuente"].isna().sum()}')
    print(f'Suma de valores nulos en fecha: {df["fecha"].isna().sum()}')
    print(f'Suma de valores nulos en centro: {df["centro"].isna().sum()}')
    print(f'Suma de valores nulos en estado: {df["estado"].isna().sum()}')
    print(f'Suma de valores nulos en sexo: {df["sexo"].isna().sum()}, Valores: {df["sexo"].unique()} ')
    print(f'Suma de valores nulos en edad: {df["edad"].isna().sum()}, Valores (min, max): ({df["edad"].min()}, {df["edad"].max()})')
    print(f'Suma de valores nulos en estado civil: {df["edocivil"].isna().sum()}, Valores: {df["edocivil"].unique()} ')
    print(f'Suma de valores nulos en nivel socioeconómico: {df["nivsoc"].isna().sum()}, Valores: {df["nivsoc"].unique()} ')
    print(f'Suma de valores nulos en motivo ConsumoDeDrogas: {df["motivo1"].isna().sum()}, Valores: {df["motivo1"].unique()} ')
    print(f'Suma de valores nulos en motivo ConsumoDeBebidasAlcoholicas: {df["motivo2"].isna().sum()}, Valores: {df["motivo2"].unique()} ')
    print(f'Suma de valores nulos en motivo ConsumoDeTabaco: {df["motivo3"].isna().sum()}, Valores: {df["motivo3"].unique()} ')
    print(f'Suma de valores nulos en motivo Otro Motivo consulta: {df["motivo4"].isna().sum()}, Valores: {df["motivo4"].unique()} ')
    print(f'Suma de valores nulos en DrogaImpacto: {df["drogaim"].isna().sum()}')
    print(f'Suma de valores nulos en DrogaPreferida: {df["drogpre"].isna().sum()}')

    print(f'Suma de valores nulos en AvTabaco: {df["tab1av"].isna().sum()}, Valores: {df["tab1av"].unique()} ')
    print(f'Suma de valores nulos en EdadInicioTabaco: {df["edadtab"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoTabaco: {df["tab1uc"].isna().sum()}, Valores: {df["tab1uc"].unique()} ')

    print(f'Suma de valores nulos en AvOtraPresentacionTabaco: {df["tab2av"].isna().sum()}, Valores: {df["tab2av"].unique()} ')
    print(f'Suma de valores nulos en EdadInicioOtraPresentacionTabaco: {df["tab2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoOtraPresentacionTabaco: {df["tab2uc"].isna().sum()}, Valores: {df["tab2uc"].unique()} ')

    print(f'Suma de valores nulos en AvAlcohol: {df["alcoav"].isna().sum()}, Valores: {df["alcoav"].unique()} ')
    print(f'Suma de valores nulos en EdadInicioAlcohol: {df["alcoe"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoAlcohol: {df["alcouc"].isna().sum()}, Valores: {df["alcouc"].unique()} ')

    print(f'Suma de valores nulos en AvMariguana: {df["mar1av"].isna().sum()}, Valores: {df["mar1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioMariguana: {df["mar1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoMariguana: {df["mar1uc"].isna().sum()}, Valores: {df["mar1uc"].unique()} ')

    print(f'Suma de vaores nulos en AvHachis: {df["mar2av"].isna().sum()}, Valores: {df["mar2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioHachis: {df["mar2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoHachis: {df["mar2uc"].isna().sum()}, Valores: {df["mar2uc"].unique()} ')

    print(f'Suma de valores nulos en AvPolvoBlanco: {df["coc1av"].isna().sum()}, Valores: {df["coc1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioPolvoBlanco: {df["coc1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoPolvoBlanco: {df["coc1uc"].isna().sum()}, Valores: {df["coc1uc"].unique()} ')

    print(f'Suma de valores nulos en AvCrack: {df["coc2av"].isna().sum()}, Valores: {df["coc2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioCrack: {df["coc2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoCrack: {df["coc2uc"].isna().sum()}, Valores: {df["coc2uc"].unique()} ')

    print(f'Suma de valores nulos en AvCocainaOtraPresentacion: {df["coc3av"].isna().sum()}, Valores: {df["coc3av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioCocainaOtraPresentacion: {df["coc3e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoCocainaOtraPresentacion: {df["coc3uc"].isna().sum()}, Valores: {df["coc3uc"].unique()} ')

    print(f'Suma de valores nulos en AvSolventes/Removedores: {df["inh1av"].isna().sum()}, Valores: {df["inh1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioSolventes/Removedores: {df["inh1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoSolventes/Removedores: {df["inh1uc"].isna().sum()}, Valores: {df["inh1uc"].unique()} ')

    print(f'Suma de valores nulos en AvPegamentos: {df["inh2av"].isna().sum()}, Valores: {df["inh2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioPegamentos: {df["inh2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoPegamentos: {df["inh2uc"].isna().sum()}, Valores: {df["inh2uc"].unique()} ')

    print(f'Suma de valores nulos en AvEsmaltesPinturas: {df["inh3av"].isna().sum()}, Valores: {df["inh3av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioEsmaltesPinturas: {df["inh3e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoEsmaltesPinturas: {df["inh3uc"].isna().sum()}, Valores: {df["inh3uc"].unique()} ')

    print(f'Suma de valores nulos en AvGasolinaCombustible: {df["inh4av"].isna().sum()}, Valores: {df["inh4av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioGasolinaCombustible: {df["inh4e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoGasolinaCombustible: {df["inh4uc"].isna().sum()}, Valores: {df["inh4uc"].unique()} ')

    print(f'Suma de valores nulos en AvOtrosInhalables: {df["inh5av"].isna().sum()}, Valores: {df["inh5av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioOtrosInhalables: {df["inh5e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoOtrosInhalables: {df["inh5uc"].isna().sum()}, Valores: {df["inh5uc"].unique()} ')

    print(f'Suma de valores nulos en AvAnfetaminas: {df["est1av"].isna().sum()}, Valores: {df["est1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioAnfetaminas: {df["est1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoAnfetaminas: {df["est1uc"].isna().sum()}, Valores: {df["est1uc"].unique()} ')

    print(f'Suma de valores nulos en AvDerivadosAnfetaminicos: {df["est2av"].isna().sum()}, Valores: {df["est2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioDerivadosAnfetaminicos: {df["est2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoDerivadosAnfetaminicos: {df["est2uc"].isna().sum()}, Valores: {df["est2uc"].unique()} ')

    print(f'Suma de valores nulos en AvAnorexigenos: {df["est3av"].isna().sum()}, Valores: {df["est3av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioAnorexigenos: {df["est3e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoAnorexigenos: {df["est3uc"].isna().sum()}, Valores: {df["est3uc"].unique()} ')

    print(f'Suma de valores nulos en AvMetanfetaminas: {df["est4av"].isna().sum()}, Valores: {df["est4av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioMetanfetaminas: {df["est4e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoMetanfetaminas: {df["est4uc"].isna().sum()}, Valores: {df["est4uc"].unique()} ')

    print(f'Suma de valores nulos en AvOtrosEstimulantes: {df["est5av"].isna().sum()}, Valores: {df["est5av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioOtrosEstimulantes: {df["est5e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoOtrosEstimulantes: {df["est5uc"].isna().sum()}, Valores: {df["est5uc"].unique()} ')

    print(f'Suma de valores nulos en AvMDMA: {df["dis1av"].isna().sum()}, Valores: {df["dis1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioMDMA: {df["dis1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoMDMA: {df["dis1uc"].isna().sum()}, Valores: {df["dis1uc"].unique()} ')

    print(f'Suma de valores nulos en AvOtrasDrogasDeDiseño: {df["dis2av"].isna().sum()}, Valores: {df["dis2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioOtrasDrogasDeDiseño: {df["dis2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoOtrasDrogasDeDiseño: {df["dis2uc"].isna().sum()}, Valores: {df["dis2uc"].unique()} ')

    print(f'Suma de valores nulos en AvLSD: {df["alu1av"].isna().sum()}, Valores: {df["alu1av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioLSD: {df["alu1e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoLSD: {df["alu1uc"].isna().sum()}, Valores: {df["alu1uc"].unique()} ')

    print(f'Suma de valores nulos en AvPlantasALUCyDerivados: {df["alu2av"].isna().sum()}, Valores: {df["alu2av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioPlantasALUCyDerivados: {df["alu2e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoPlantasALUCyDerivados: {df["alu2uc"].isna().sum()}, Valores: {df["alu2uc"].unique()} ')

    print(f'Suma de valores nulos en AvPCP: {df["alu3av"].isna().sum()}, Valores: {df["alu3av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioPCP: {df["alu3e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoPCP: {df["alu3uc"].isna().sum()}, Valores: {df["alu3uc"].unique()} ')

    print(f'Suma de valores nulos en AvKetamina: {df["alu4av"].isna().sum()}, Valores: {df["alu4av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioKetamina: {df["alu4e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoKetamina: {df["alu4uc"].isna().sum()}, Valores: {df["alu4uc"].unique()} ')

    print(f'Suma de valores nulos en AvOtrasDrogasALUCyDISO: {df["alu5av"].isna().sum()}, Valores: {df["alu5av"].unique()} ')
    # print(f'Suma de valores nulos en EdadInicioOtrasDrogasALUCyDISO: {df["alu5e"].isna().sum()}')
    print(f'Suma de valores nulos en UltimoConsumoOtrasDrogasALUCyDISO: {df["alu5uc"].isna().sum()}, Valores: {df["alu5uc"].unique()} ')

    print(f'Suma de valores nulos en Problemas de salud: {df["prob1"].isna().sum()}, Valores: {df["prob1"].unique()} ')
    print(f'Suma de valores nulos en Accidentes o lesiones: {df["prob2"].isna().sum()}, Valores: {df["prob2"].unique()} ')
    print(f'Suma de valores nulos en Problemas familiares: {df["prob3"].isna().sum()}, Valores: {df["prob3"].unique()} ')
    print(f'Suma de valores nulos en Problemas escolares: {df["prob4"].isna().sum()}, Valores: {df["prob4"].unique()} ')
    print(f'Suma de valores nulos en Problemas laborales: {df["prob5"].isna().sum()}, Valores: {df["prob5"].unique()} ')
    print(f'Suma de valores nulos en Problemas psicologicos: {df["prob6"].isna().sum()}, Valores: {df["prob6"].unique()} ')
    print(f'Suma de valores nulos en Problemas legales: {df["prob7"].isna().sum()}, Valores: {df["prob7"].unique()} ')
    print(f'Suma de valores nulos en Conducta antisocial o delictiva: {df["prob8"].isna().sum()}, Valores: {df["prob8"].unique()} ')
    print(f'Suma de valores nulos en Otros problemas: {df["prob9"].isna().sum()}, Valores: {df["prob9"].unique()} ')

    print(f'Suma de valores nulos en Tipo Uso de drogas: {df["tipousu"].isna().sum()}, Valores: {df["tipousu"].unique()} ')
```

La primera funcion Read_data nos ayuda a leer el archivo con el que vamos a trabajar.
La segunda funcion es la funcion que nos permite eexplorar las variables que trabajaremos analizando si tiene valores vacios y su contenido .

```
Tamaño del DataFrame: (10269, 242)
Suma de valores nulos en folio: 0, Valores Duplicados: 0
Suma de valores nulos en fuente: 0
Suma de valores nulos en fecha: 0
Suma de valores nulos en centro: 0
Suma de valores nulos en estado: 0
Suma de valores nulos en sexo: 0, Valores: [1 2] 
Suma de valores nulos en edad: 0, Valores (min, max): (6, 99)
Suma de valores nulos en estado civil: 0, Valores: [3 1 2 0 4 5 6] 
Suma de valores nulos en nivel socioeconómico: 0, Valores: [4 0 3 2 1 5] 
Suma de valores nulos en motivo ConsumoDeDrogas: 0, Valores: [0 1] 
Suma de valores nulos en motivo ConsumoDeBebidasAlcoholicas: 0, Valores: [1 0] 
Suma de valores nulos en motivo ConsumoDeTabaco: 0, Valores: [1 0] 
Suma de valores nulos en motivo Otro Motivo consulta: 0, Valores: [0 1] 
Suma de valores nulos en DrogaImpacto: 0
Suma de valores nulos en DrogaPreferida: 0
Suma de valores nulos en AvTabaco: 0, Valores: [1 2] 
Suma de valores nulos en EdadInicioTabaco: 0
Suma de valores nulos en UltimoConsumoTabaco: 0, Valores: [1 2 0 4 3] 
Suma de valores nulos en AvOtraPresentacionTabaco: 0, Valores: [2 1] 
Suma de valores nulos en EdadInicioOtraPresentacionTabaco: 0
Suma de valores nulos en UltimoConsumoOtraPresentacionTabaco: 0, Valores: [0 2 1 3 4] 
Suma de valores nulos en AvAlcohol: 0, Valores: [1 2] 
Suma de valores nulos en EdadInicioAlcohol: 0
Suma de valores nulos en UltimoConsumoAlcohol: 0, Valores: [3 4 0 2 1] 
Suma de valores nulos en AvMariguana: 0, Valores: [1 2] 
Suma de valores nulos en UltimoConsumoMariguana: 0, Valores: [0 4 3 1 2] 
Suma de vaores nulos en AvHachis: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoHachis: 0, Valores: [0 2 4 1 3] 
Suma de valores nulos en AvPolvoBlanco: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoPolvoBlanco: 0, Valores: [0 4 2 1 3] 
Suma de valores nulos en AvCrack: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoCrack: 0, Valores: [0 3 2 1 4] 
Suma de valores nulos en AvCocainaOtraPresentacion: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoCocainaOtraPresentacion: 0, Valores: [0 2 4 1 3] 
Suma de valores nulos en AvSolventes/Removedores: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoSolventes/Removedores: 0, Valores: [0 4 3 1 2] 
Suma de valores nulos en AvPegamentos: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoPegamentos: 0, Valores: [0 4 1 3 2] 
Suma de valores nulos en AvEsmaltesPinturas: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoEsmaltesPinturas: 0, Valores: [0 3 4 2 1] 
Suma de valores nulos en AvGasolinaCombustible: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoGasolinaCombustible: 0, Valores: [0 3 2 4] 
Suma de valores nulos en AvOtrosInhalables: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoOtrosInhalables: 0, Valores: [0 4 3 1 2] 
Suma de valores nulos en AvAnfetaminas: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoAnfetaminas: 0, Valores: [0 2 1 4 3] 
Suma de valores nulos en AvDerivadosAnfetaminicos: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoDerivadosAnfetaminicos: 0, Valores: [0 2 4 1 3] 
Suma de valores nulos en AvAnorexigenos: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoAnorexigenos: 0, Valores: [0 2 1 4 3] 
Suma de valores nulos en AvMetanfetaminas: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoMetanfetaminas: 0, Valores: [0 4 2 3 1] 
Suma de valores nulos en AvOtrosEstimulantes: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoOtrosEstimulantes: 0, Valores: [0 4 3 1 2] 
Suma de valores nulos en AvMDMA: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoMDMA: 0, Valores: [0 4 1 3 2] 
Suma de valores nulos en AvOtrasDrogasDeDiseño: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoOtrasDrogasDeDiseño: 0, Valores: [0 4 1 3 2] 
Suma de valores nulos en AvLSD: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoLSD: 0, Valores: [0 4 3 1 2] 
Suma de valores nulos en AvPlantasALUCyDerivados: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoPlantasALUCyDerivados: 0, Valores: [0 4 3 1 2] 
Suma de valores nulos en AvPCP: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoPCP: 0, Valores: [0 4 2 3 1] 
Suma de valores nulos en AvKetamina: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoKetamina: 0, Valores: [0 4 1 3] 
Suma de valores nulos en AvOtrasDrogasALUCyDISO: 0, Valores: [2 1] 
Suma de valores nulos en UltimoConsumoOtrasDrogasALUCyDISO: 0, Valores: [0 4 2 1 3] 
Suma de valores nulos en Problemas de salud: 0, Valores: [0 1] 
Suma de valores nulos en Accidentes o lesiones: 0, Valores: [0 1] 
Suma de valores nulos en Problemas familiares: 0, Valores: [0 1] 
Suma de valores nulos en Problemas escolares: 0, Valores: [0 1] 
Suma de valores nulos en Problemas laborales: 0, Valores: [0 1] 
Suma de valores nulos en Problemas psicologicos: 0, Valores: [0 1] 
Suma de valores nulos en Problemas legales: 0, Valores: [0 1] 
Suma de valores nulos en Conducta antisocial o delictiva: 0, Valores: [0 1] 
Suma de valores nulos en Otros problemas: 0, Valores: [0 1] 
Suma de valores nulos en Tipo Uso de drogas: 0, Valores: [2 3 4 9 0 5 1]
```

Este es el resultado que se obtiene, en lo que debemos de prestar atencion es en que no tenga vacios y los valores que contiene la variable sean los que se presentan en el diccionario que se puede obtener del archivo <span style="color: #ff9900;">.sav</span>. Aparentemente en esta exploracion no hay ningun problema para empezar a trabajar el nuevo df.

```python
def Proc_Fecha(df):
    df['FechaRegistro'] = pd.to_datetime(df['fecha'], errors='coerce')
    return df

def Proc_Centro(df):
    diccionario_centro_costo_01 = {
    1: "Alvaro Obregon",
    2: "Azcapotzalco",
    3: "Benito Juarez",
    4: "Coyoacan",
    5: "Cuauhtemoc Ote",
    6: "Cuauhtemoc Pte",
    7: "Chalco",
    8: "Ecatepec",
    9: "Gustavo A. Madero Nte.",
    10: "Gustavo A. Madero Ote",
    11: "Iztapalapa Poniente",
    12: "Iztapalapa Oriente",
    13: "Miguel Hidalgo",
    14: "Naucalpan",
    15: "Nezahualcoyotl",
    16: "Tlalpan",
    17: "Tlalnepantla",
    18: "Venustiano Carranza",
    19: "Acapulco",
    20: "Aguascalientes",
    21: "Cancun",
    22: "Celaya",
    23: "Chihuahua",
    24: "Cd. Juarez",
    25: "Colima",
    26: "Cuernavaca",
    27: "Culiacan",
    28: "Durango",
    29: "Guadalajara Centro",
    30: "Guadalupe",
    31: "Hermosillo",
    32: "Xalapa",
    33: "La Paz",
    34: "León",
    35: "Mazatlán",
    36: "Mérida",
    37: "Mexicali",
    38: "Monterrey",
    39: "Pachuca",
    40: "Poza Rica",
    41: "Puebla",
    42: "Puerto Vallarta",
    43: "Queretaro",
    44: "Saltillo",
    45: "San Luis Potosi",
    46: "Tampico",
    47: "UTCE Tijuana",
    48: "Tlaquepaque",
    49: "Toluca",
    50: "Laguna",
    51: "Tuxtla Gutierrez",
    52: "UTCE Occidente",
    53: "Zacatecas",
    54: "UTCE Poniente",
    55: "Salamanca",
    56: "Los Mochis",
    57: "Guasave",
    58: "Guamuchil",
    59: "Chimalhuacan",
    60: "Irapuato",
    61: "Zamora",
    62: "UTCE Norte",
    63: "Guadalajara Sur",
    64: "UTR Occidente",
    65: "San Luis Rio Colorado",
    66: "UTR Nuevo Leon",
    67: "Tehuacan",
    68: "UTR Noroccidente",
    69: "Tepic",
    70: "Apodaca",
    71: "Cuajimalpa",
    72: "Cd. Victoria",
    73: "Clínica de metadona",
    74: "Tecomán",
    75: "Manzanillo",
    76: "Cozumel",
    77: "Oaxaca",
    78: "San Nicolás de los Garza",
    79: "CIJ Tijuana",
    80: "Cd. del Carmen",
    81: "Villahermosa",
    82: "Acapulco diamante",
    83: "San jose del Cabo"
}
    df['CentroCostoId'] = df['centro'].map(diccionario_centro_costo_01)
    return df

def Proc_Estado(df):
    diccionario_estado_01 = {
    1: "Aguascalientes",
    2: "Baja California",
    3: "Baja California Sur",
    4: "Campeche",
    5: "Coahuila",
    6: "Colima",
    7: "Chiapas",
    8: "Chihuahua",
    9: "Distrito Federal",
    10: "Durango",
    11: "Guanajuato",
    12: "Guerrero",
    13: "Hidalgo",
    14: "Jalisco",
    15: "Estado de México",
    16: "Michoacán",
    17: "Morelos",
    18: "Nayarit",
    19: "Nuevo León",
    20: "Oaxaca",
    21: "Puebla",
    22: "Querétaro",
    23: "Quintana Roo",
    24: "San Luis Potosí",
    25: "Sinaloa",
    26: "Sonora",
    27: "Tabasco",
    28: "Tamaulipas",
    29: "Tlaxcala",
    30: "Veracruz",
    31: "Yucatán",
    32: "Zacatecas"
}
    df['Estado'] = df['estado'].map(diccionario_estado_01)
    return df

def Proc_Drogas(df):
    diccionario_droga_impacto_01 = {
    0: "Sin información",
    1: "Tabaco / cigarros",
    2: "Tabaco otra presentación",
    3: "Alcohol / bebidas alcohólicas",
    4: "Mariguana / Cannabis",
    5: "Hachís",
    6: "Cocaína / polvo blanco",
    7: "Crack (de base libre)",
    8: "Otros tipos de cocaína",
    9: "Inhalables",
    10: "Solventes y removedores",
    11: "Pegamentos",
    12: "Esmaltes y pinturas",
    13: "Gasolinas y combustibles",
    14: "Estimulantes",
    15: "Anfetamina",
    16: "Derivados anfetamínicos",
    17: "Anoréxigenos",
    18: "Metanfetamina",
    19: "MDMA (éxtasis)",
    20: "Drogas de diseño",
    21: "Alucinógenos",
    22: "Plantas aluc y derivados",
    23: "LSD",
    24: "PCP",
    25: "Ketamina",
    26: "Depresores",
    27: "Benzodiacepinas",
    28: "Rohypnol",
    29: "Barbitúricos",
    30: "Sedantes hipnóticos",
    31: "GHB",
    32: "Opio",
    33: "Morfina",
    34: "Heroína blanca",
    35: "Heroína negra",
    36: "Opiáceos de origen natural",
    37: "Opiáceos Sintéticos",
    38: "Pastillas",
    39: "Nitritos (poppers)",
    40: "Esteroides anabólicos",
    41: "Sustancias no clasificadas",
    42: "Otras",
    99: "ninguna/sin informacion"
}
    df['DrogaImpacto'] = df['drogaim'].map(diccionario_droga_impacto_01)
    df['DrogaPreferida'] = df['drogpre'].map(diccionario_droga_impacto_01)
    return df

def Proc_TipoUsoDrogas(df):
    diccionario_tipo_uso_01 = {
    0: "Sin información",
    1: "Experimental",
    2: "Social u ocasional",
    3: "Funcional",
    4: "Disfuncional",
    5: "En remisión",
    9: "No aplica"
}
    df['TipoUsoDrogas'] = df['tipousu'].map(diccionario_tipo_uso_01)
    return df

def Mod_data(df):
    df = Proc_Fecha(df)
    df = Proc_Centro(df)
    df = Proc_Estado(df)
    df = Proc_Drogas(df)
    df = Proc_TipoUsoDrogas(df)
    return df
```

Se crean estas funciones que contienen diccionarios para poder transformar las variables, al final todas estas tranformaciones se ejecutan en la funcion <span style="color: #ff9900;">Mod_data</span>. La idea principal de hacer la transformar es que cuando homologuemos todo este formato 2004-2009 sea que tengamos los mismos valores para que sea mas facil hacer una recodificacion para el RIECS-SM

```python
def create_new_df(df):
    new_df = pd.DataFrame()
    new_df['FolioId'] = df['folio']
    new_df['Fuente'] = df['fuente']
    new_df['FechaRegistro'] = df['FechaRegistro']
    new_df['CentroCostoId'] = df['CentroCostoId']
    new_df['Estado'] = df['Estado']
    new_df['SexoId'] = df['sexo']
    new_df['Edad'] = df['edad']
    new_df['ComunEstadoCivilId'] = df['edocivil']
    new_df['ComunEstratoSocialId'] = df['nivsoc']
    new_df['ConsumoDeDrogas'] = df['motivo1']
    new_df['ConsumoDeBebidasAlcoholicas'] = df['motivo2']
    new_df['ConsumoDeTabaco'] = df['motivo3']   
    new_df['OtroMotivoConsulta'] = df['motivo4']
    new_df['DrogaImpacto'] = df['DrogaImpacto']
    new_df['DrogaPreferida'] = df['DrogaPreferida']
    new_df['TipoUsoDrogas'] = df['TipoUsoDrogas']
  
    new_df['AvTabaco'] = df['tab1av']
    new_df['EdadInicioTabaco'] = df['edadtab']
    new_df['UltimoConsumoTabaco'] = df['tab1uc']

    new_df['AvOtraPresentacionTabaco'] = df['tab2av']
    new_df['EdadInicioOtraPresentacionTabaco'] = df['tab2e']
    new_df['UltimoConsumoOtraPresentacionTabaco'] = df['tab2uc']

    new_df['AvAlcohol'] = df['alcoav']
    new_df['EdadInicioAlcohol'] = df['alcoe']
    new_df['UltimoConsumoAlcohol'] = df['alcouc']

    new_df['AvMariguana'] = df['mar1av']
    # new_df['EdadInicioMariguana'] = df['mar1e']
    new_df['UltimoConsumoMariguana'] = df['mar1uc']

    new_df['AvHachis'] = df['mar2av']
    # new_df['EdadInicioHachis'] = df['mar2e']
    new_df['UltimoConsumoHachis'] = df['mar2uc']

    new_df['AvPolvoBlanco'] = df['coc1av']
    # new_df['EdadInicioPolvoBlanco'] = df['coc1e']
    new_df['UltimoConsumoPolvoBlanco'] = df['coc1uc']

    new_df['AvCrack'] = df['coc2av']
    # new_df['EdadInicioCrack'] = df['coc2e']
    new_df['UltimoConsumoCrack'] = df['coc2uc']

    new_df['AvCocainaOtraPresentacion'] = df['coc3av']
    # new_df['EdadInicioCocainaOtraPresentacion'] = df['coc3e']
    new_df['UltimoConsumoCocainaOtraPresentacion'] = df['coc3uc']

    new_df['AvSolventesRemovedores'] = df['inh1av']
    # new_df['EdadInicioSolventesRemovedores'] = df['inh1e']
    new_df['UltimoConsumoSolventesRemovedores'] = df['inh1uc']

    new_df['AvPegamentos'] = df['inh2av']
    # new_df['EdadInicioPegamentos'] = df['inh2e']
    new_df['UltimoConsumoPegamentos'] = df['inh2uc']

    new_df['AvEsmaltesPinturas'] = df['inh3av']
    # new_df['EdadInicioEsmaltesPinturas'] = df['inh3e']
    new_df['UltimoConsumoEsmaltesPinturas'] = df['inh3uc']

    new_df['AvGasolinaCombustible'] = df['inh4av']
    # new_df['EdadInicioGasolinaCombustible'] = df['inh4e']
    new_df['UltimoConsumoGasolinaCombustible'] = df['inh4uc']

    new_df['AvOtrosInhalables'] = df['inh5av']
    # new_df['EdadInicioOtrosInhalables'] = df['inh5e']
    new_df['UltimoConsumoOtrosInhalables'] = df['inh5uc']

    new_df['AvAnfetaminas'] = df['est1av']
    # new_df['EdadInicioAnfetaminas'] = df['est1e']
    new_df['UltimoConsumoAnfetaminas'] = df['est1uc']

    new_df['AvDerivadosAnfetaminicos'] = df['est2av']
    # new_df['EdadInicioDerivadosAnfetaminicos'] = df['est2e']
    new_df['UltimoConsumoDerivadosAnfetaminicos'] = df['est2uc']

    new_df['AvAnorexigenos'] = df['est3av']
    # new_df['EdadInicioAnorexigenos'] = df['est3e']
    new_df['UltimoConsumoAnorexigenos'] = df['est3uc']

    new_df['AvMetanfetaminas'] = df['est4av']
    # new_df['EdadInicioMetanfetaminas'] = df['est4e']
    new_df['UltimoConsumoMetanfetaminas'] = df['est4uc']

    new_df['AvOtrosEstimulantes'] = df['est5av']
    # new_df['EdadInicioOtrosEstimulantes'] = df['est5e']
    new_df['UltimoConsumoOtrosEstimulantes'] = df['est5uc']

    new_df['AvMDMA'] = df['dis1av']
    # new_df['EdadInicioMDMA'] = df['dis1e']
    new_df['UltimoConsumoMDMA'] = df['dis1uc']

    new_df['AvOtrasDrogasDeDiseño'] = df['dis2av']
    # new_df['EdadInicioOtrasDrogasDeDiseño'] = df['dis2e']
    new_df['UltimoConsumoOtrasDrogasDeDiseño'] = df['dis2uc']

    new_df['AvLSD'] = df['alu1av']
    # new_df['EdadInicioLSD'] = df['alu1e']
    new_df['UltimoConsumoLSD'] = df['alu1uc']

    new_df['AvPlantasALUCyDerivados'] = df['alu2av']
    # new_df['EdadInicioPlantasALUCyDerivados'] = df['alu2e']
    new_df['UltimoConsumoPlantasALUCyDerivados'] = df['alu2uc']

    new_df['AvPCP'] = df['alu3av']
    # new_df['EdadInicioPCP'] = df['alu3e']
    new_df['UltimoConsumoPCP'] = df['alu3uc']

    new_df['AvKetamina'] = df['alu4av']
    # new_df['EdadInicioKetamina'] = df['alu4e']
    new_df['UltimoConsumoKetamina'] = df['alu4uc']

    new_df['AvOtrasDrogasALUCyDISO'] = df['alu5av']
    # new_df['EdadInicioOtrasDrogasALUCyDISO'] = df['alu5e']
    new_df['UltimoConsumoOtrasDrogasALUCyDISO'] = df['alu5uc']

    new_df['ProblemasSalud'] = df['prob1']
    new_df['ProblemasAccidentesLesiones'] = df['prob2']
    new_df['ProblemasFamiliares'] = df['prob3']
    new_df['ProblemasEscolares'] = df['prob4']
    new_df['ProblemasLaborales'] = df['prob5']
    new_df['ProblemasPsicologicos'] = df['prob6']
    new_df['ProblemasLegales'] = df['prob7']
    new_df['ConductaAntisocialDelictiva'] = df['prob8']
    new_df['OtrosProblemas'] = df['prob9']

    return new_df
```

En esta funcion creamos el nuevo df, las unicas variables que cambian son las que transformamos con los diccionarios con las funciones pasadas

```python
def Recodify_data(new_df):
    new_df['Fuente'] = pd.to_numeric(new_df['Fuente'], errors='coerce')
    new_df['Fuente'] = new_df['Fuente'].map({0: 'Sin informacion', 1: 'Paciente', 2: 'Paciente y fam u otros', 3: 'Familiar(es) u otros'}).astype('category')

    new_df['SexoId'] = pd.to_numeric(new_df['SexoId'], errors='coerce')
    new_df['SexoId'] = new_df['SexoId'].map({1: 'Hombre', 2: 'Mujer'}).astype('category')

    new_df['CentroCostoId'] = new_df['CentroCostoId'].astype('category')

    new_df['Estado'] = new_df['Estado'].astype('category')

    new_df['Edad'] = new_df['Edad'].astype('float')

    new_df['ComunEstadoCivilId'] = pd.to_numeric(new_df['ComunEstadoCivilId'], errors='coerce')
    new_df['ComunEstadoCivilId'] = new_df['ComunEstadoCivilId'].map({0:'No identificado', 1: 'Soltero(a)', 2: 'Casado(a)', 3: 'Union libre', 4: 'Separado(a)',5: 'Divorciado(a)', 6: 'Viudo(a)', 9: 'No especificado'}).astype('category')
  
    new_df['ComunEstratoSocialId'] = pd.to_numeric(new_df['ComunEstratoSocialId'], errors='coerce')
    new_df['ComunEstratoSocialId'] = new_df['ComunEstratoSocialId'].map({0: 'No identificado', 1: 'Alto', 2: 'Medio Alto', 3: 'Medio Bajo', 4: 'Bajo', 5: 'Muy Bajo', 9: 'No especificado'}).astype('category')

    new_df['ConsumoDeDrogas'] = pd.to_numeric(new_df['ConsumoDeDrogas'], errors='coerce')
    new_df['ConsumoDeDrogas'] = new_df['ConsumoDeDrogas'].map({0: 'No', 1: 'Sí'}).astype('category')
  
    new_df['ConsumoDeBebidasAlcoholicas'] = pd.to_numeric(new_df['ConsumoDeBebidasAlcoholicas'], errors='coerce')
    new_df['ConsumoDeBebidasAlcoholicas'] = new_df['ConsumoDeBebidasAlcoholicas'].map({0: 'No', 1: 'Sí'}).astype('category')

    new_df['ConsumoDeTabaco'] = pd.to_numeric(new_df['ConsumoDeTabaco'], errors='coerce')
    new_df['ConsumoDeTabaco'] = new_df['ConsumoDeTabaco'].map({0: 'No', 1: 'Sí'}).astype('category')
  
    new_df['OtroMotivoConsulta'] = pd.to_numeric(new_df['OtroMotivoConsulta'], errors='coerce')
    new_df['OtroMotivoConsulta'] = new_df['OtroMotivoConsulta'].map({0: 'No', 1: 'Sí'}).astype('category')

    new_df['DrogaImpacto'] = new_df['DrogaImpacto'].astype('category')
    new_df['DrogaPreferida'] = new_df['DrogaPreferida'].astype('category')

    new_df['TipoUsoDrogas'] = new_df['TipoUsoDrogas'].astype('category')

    new_df['AvTabaco'] = pd.to_numeric(new_df['AvTabaco'], errors='coerce')
    new_df['AvTabaco'] = new_df['AvTabaco'].map({1:'Si', 2:'No'}).astype('category')
    new_df['EdadInicioTabaco'] = new_df['EdadInicioTabaco'].astype('float')
    new_df['UltimoConsumoTabaco'] = new_df['UltimoConsumoTabaco'].astype('category')
    new_df['UltimoConsumoTabaco'] = new_df['UltimoConsumoTabaco'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvOtraPresentacionTabaco'] = pd.to_numeric(new_df['AvOtraPresentacionTabaco'], errors='coerce')
    new_df['AvOtraPresentacionTabaco'] = new_df['AvOtraPresentacionTabaco'].map({1:'Si', 2:'No'}).astype('category')
    new_df['EdadInicioOtraPresentacionTabaco'] = pd.to_numeric(new_df['EdadInicioOtraPresentacionTabaco'], errors='coerce')
    new_df['UltimoConsumoOtraPresentacionTabaco'] = new_df['UltimoConsumoOtraPresentacionTabaco'].astype('category')
    new_df['UltimoConsumoOtraPresentacionTabaco'] = new_df['UltimoConsumoOtraPresentacionTabaco'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvAlcohol'] = pd.to_numeric(new_df['AvAlcohol'], errors='coerce')
    new_df['AvAlcohol'] = new_df['AvAlcohol'].map({1:'Si', 2:'No'}).astype('category')
    new_df['EdadInicioAlcohol'] = pd.to_numeric(new_df['EdadInicioAlcohol'], errors='coerce')
    new_df['UltimoConsumoAlcohol'] = new_df['UltimoConsumoAlcohol'].astype('category')
    new_df['UltimoConsumoAlcohol'] = new_df['UltimoConsumoAlcohol'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvMariguana'] = pd.to_numeric(new_df['AvMariguana'], errors='coerce')
    new_df['AvMariguana'] = new_df['AvMariguana'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioMariguana'] = pd.to_numeric(new_df['EdadInicioMariguana'], errors='coerce')
    new_df['UltimoConsumoMariguana'] = new_df['UltimoConsumoMariguana'].astype('category')
    new_df['UltimoConsumoMariguana'] = new_df['UltimoConsumoMariguana'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvHachis'] = pd.to_numeric(new_df['AvHachis'], errors='coerce')
    new_df['AvHachis'] = new_df['AvHachis'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioHachis'] = pd.to_numeric(new_df['EdadInicioHachis'], errors='coerce')
    new_df['UltimoConsumoHachis'] = new_df['UltimoConsumoHachis'].astype('category')
    new_df['UltimoConsumoHachis'] = new_df['UltimoConsumoHachis'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvPolvoBlanco'] = pd.to_numeric(new_df['AvPolvoBlanco'], errors='coerce')
    new_df['AvPolvoBlanco'] = new_df['AvPolvoBlanco'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioPolvoBlanco'] = pd.to_numeric(new_df['EdadInicioPolvoBlanco'], errors='coerce')
    new_df['UltimoConsumoPolvoBlanco'] = new_df['UltimoConsumoPolvoBlanco'].astype('category')
    new_df['UltimoConsumoPolvoBlanco'] = new_df['UltimoConsumoPolvoBlanco'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvCrack'] = pd.to_numeric(new_df['AvCrack'], errors='coerce')
    new_df['AvCrack'] = new_df['AvCrack'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioCrack'] = pd.to_numeric(new_df['EdadInicioCrack'], errors='coerce')
    new_df['UltimoConsumoCrack'] = new_df['UltimoConsumoCrack'].astype('category')
    new_df['UltimoConsumoCrack'] = new_df['UltimoConsumoCrack'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvCocainaOtraPresentacion'] = pd.to_numeric(new_df['AvCocainaOtraPresentacion'], errors='coerce')
    new_df['AvCocainaOtraPresentacion'] = new_df['AvCocainaOtraPresentacion'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioCocainaOtraPresentacion'] = pd.to_numeric(new_df['EdadInicioCocainaOtraPresentacion'], errors='coerce')
    new_df['UltimoConsumoCocainaOtraPresentacion'] = new_df['UltimoConsumoCocainaOtraPresentacion'].astype('category')
    new_df['UltimoConsumoCocainaOtraPresentacion'] = new_df['UltimoConsumoCocainaOtraPresentacion'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvSolventesRemovedores'] = pd.to_numeric(new_df['AvSolventesRemovedores'], errors='coerce')
    new_df['AvSolventesRemovedores'] = new_df['AvSolventesRemovedores'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioSolventesRemovedores'] = pd.to_numeric(new_df['EdadInicioSolventesRemovedores'], errors='coerce')
    new_df['UltimoConsumoSolventesRemovedores'] = new_df['UltimoConsumoSolventesRemovedores'].astype('category')
    new_df['UltimoConsumoSolventesRemovedores'] = new_df['UltimoConsumoSolventesRemovedores'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvPegamentos'] = pd.to_numeric(new_df['AvPegamentos'], errors='coerce')
    new_df['AvPegamentos'] = new_df['AvPegamentos'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioPegamentos'] = pd.to_numeric(new_df['EdadInicioPegamentos'], errors='coerce')
    new_df['UltimoConsumoPegamentos'] = new_df['UltimoConsumoPegamentos'].astype('category')
    new_df['UltimoConsumoPegamentos'] = new_df['UltimoConsumoPegamentos'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvEsmaltesPinturas'] = pd.to_numeric(new_df['AvEsmaltesPinturas'], errors='coerce')
    new_df['AvEsmaltesPinturas'] = new_df['AvEsmaltesPinturas'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioEsmaltesPinturas'] = pd.to_numeric(new_df['EdadInicioEsmaltesPinturas'], errors='coerce')
    new_df['UltimoConsumoEsmaltesPinturas'] = new_df['UltimoConsumoEsmaltesPinturas'].astype('category')
    new_df['UltimoConsumoEsmaltesPinturas'] = new_df['UltimoConsumoEsmaltesPinturas'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvGasolinaCombustible'] = pd.to_numeric(new_df['AvGasolinaCombustible'], errors='coerce')
    new_df['AvGasolinaCombustible'] = new_df['AvGasolinaCombustible'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioGasolinaCombustible'] = pd.to_numeric(new_df['EdadInicioGasolinaCombustible'], errors='coerce')
    new_df['UltimoConsumoGasolinaCombustible'] = new_df['UltimoConsumoGasolinaCombustible'].astype('category')
    new_df['UltimoConsumoGasolinaCombustible'] = new_df['UltimoConsumoGasolinaCombustible'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvOtrosInhalables'] = pd.to_numeric(new_df['AvOtrosInhalables'], errors='coerce')
    new_df['AvOtrosInhalables'] = new_df['AvOtrosInhalables'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioOtrosInhalables'] = pd.to_numeric(new_df['EdadInicioOtrosInhalables'], errors='coerce')
    new_df['UltimoConsumoOtrosInhalables'] = new_df['UltimoConsumoOtrosInhalables'].astype('category')
    new_df['UltimoConsumoOtrosInhalables'] = new_df['UltimoConsumoOtrosInhalables'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvAnfetaminas'] = pd.to_numeric(new_df['AvAnfetaminas'], errors='coerce')
    new_df['AvAnfetaminas'] = new_df['AvAnfetaminas'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioAnfetaminas'] = pd.to_numeric(new_df['EdadInicioAnfetaminas'], errors='coerce')
    new_df['UltimoConsumoAnfetaminas'] = new_df['UltimoConsumoAnfetaminas'].astype('category')
    new_df['UltimoConsumoAnfetaminas'] = new_df['UltimoConsumoAnfetaminas'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvDerivadosAnfetaminicos'] = pd.to_numeric(new_df['AvDerivadosAnfetaminicos'], errors='coerce')
    new_df['AvDerivadosAnfetaminicos'] = new_df['AvDerivadosAnfetaminicos'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioDerivadosAnfetaminicos'] = pd.to_numeric(new_df['EdadInicioDerivadosAnfetaminicos'], errors='coerce')
    new_df['UltimoConsumoDerivadosAnfetaminicos'] = new_df['UltimoConsumoDerivadosAnfetaminicos'].astype('category')
    new_df['UltimoConsumoDerivadosAnfetaminicos'] = new_df['UltimoConsumoDerivadosAnfetaminicos'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvAnorexigenos'] = pd.to_numeric(new_df['AvAnorexigenos'], errors='coerce')
    new_df['AvAnorexigenos'] = new_df['AvAnorexigenos'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioAnorexigenos'] = pd.to_numeric(new_df['EdadInicioAnorexigenos'], errors='coerce')
    new_df['UltimoConsumoAnorexigenos'] = new_df['UltimoConsumoAnorexigenos'].astype('category')
    new_df['UltimoConsumoAnorexigenos'] = new_df['UltimoConsumoAnorexigenos'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvMetanfetaminas'] = pd.to_numeric(new_df['AvMetanfetaminas'], errors='coerce')
    new_df['AvMetanfetaminas'] = new_df['AvMetanfetaminas'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioMetanfetaminas'] = pd.to_numeric(new_df['EdadInicioMetanfetaminas'], errors='coerce')
    new_df['UltimoConsumoMetanfetaminas'] = new_df['UltimoConsumoMetanfetaminas'].astype('category')
    new_df['UltimoConsumoMetanfetaminas'] = new_df['UltimoConsumoMetanfetaminas'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvOtrosEstimulantes'] = pd.to_numeric(new_df['AvOtrosEstimulantes'], errors='coerce')
    new_df['AvOtrosEstimulantes'] = new_df['AvOtrosEstimulantes'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioOtrosEstimulantes'] = pd.to_numeric(new_df['EdadInicioOtrosEstimulantes'], errors='coerce')
    new_df['UltimoConsumoOtrosEstimulantes'] = new_df['UltimoConsumoOtrosEstimulantes'].astype('category')
    new_df['UltimoConsumoOtrosEstimulantes'] = new_df['UltimoConsumoOtrosEstimulantes'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvMDMA'] = pd.to_numeric(new_df['AvMDMA'], errors='coerce')
    new_df['AvMDMA'] = new_df['AvMDMA'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioMDMA'] = pd.to_numeric(new_df['EdadInicioMDMA'], errors='coerce')
    new_df['UltimoConsumoMDMA'] = new_df['UltimoConsumoMDMA'].astype('category')
    new_df['UltimoConsumoMDMA'] = new_df['UltimoConsumoMDMA'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvOtrasDrogasDeDiseño'] = pd.to_numeric(new_df['AvOtrasDrogasDeDiseño'], errors='coerce')
    new_df['AvOtrasDrogasDeDiseño'] = new_df['AvOtrasDrogasDeDiseño'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioOtrasDrogasDeDiseño'] = pd.to_numeric(new_df['EdadInicioOtrasDrogasDeDiseño'], errors='coerce')
    new_df['UltimoConsumoOtrasDrogasDeDiseño'] = new_df['UltimoConsumoOtrasDrogasDeDiseño'].astype('category')
    new_df['UltimoConsumoOtrasDrogasDeDiseño'] = new_df['UltimoConsumoOtrasDrogasDeDiseño'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvLSD'] = pd.to_numeric(new_df['AvLSD'], errors='coerce')
    new_df['AvLSD'] = new_df['AvLSD'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioLSD'] = pd.to_numeric(new_df['EdadInicioLSD'], errors='coerce')
    new_df['UltimoConsumoLSD'] = new_df['UltimoConsumoLSD'].astype('category')
    new_df['UltimoConsumoLSD'] = new_df['UltimoConsumoLSD'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvPlantasALUCyDerivados'] = pd.to_numeric(new_df['AvPlantasALUCyDerivados'], errors='coerce')
    new_df['AvPlantasALUCyDerivados'] = new_df['AvPlantasALUCyDerivados'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioPlantasALUCyDerivados'] = pd.to_numeric(new_df['EdadInicioPlantasALUCyDerivados'], errors='coerce')
    new_df['UltimoConsumoPlantasALUCyDerivados'] = new_df['UltimoConsumoPlantasALUCyDerivados'].astype('category')
    new_df['UltimoConsumoPlantasALUCyDerivados'] = new_df['UltimoConsumoPlantasALUCyDerivados'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvPCP'] = pd.to_numeric(new_df['AvPCP'], errors='coerce')
    new_df['AvPCP'] = new_df['AvPCP'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioPCP'] = pd.to_numeric(new_df['EdadInicioPCP'], errors='coerce')
    new_df['UltimoConsumoPCP'] = new_df['UltimoConsumoPCP'].astype('category')
    new_df['UltimoConsumoPCP'] = new_df['UltimoConsumoPCP'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  
    new_df['AvKetamina'] = pd.to_numeric(new_df['AvKetamina'], errors='coerce')
    new_df['AvKetamina'] = new_df['AvKetamina'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioKetamina'] = pd.to_numeric(new_df['EdadInicioKetamina'], errors='coerce')
    new_df['UltimoConsumoKetamina'] = new_df['UltimoConsumoKetamina'].astype('category')
    new_df['UltimoConsumoKetamina'] = new_df['UltimoConsumoKetamina'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')

    new_df['AvOtrasDrogasALUCyDISO'] = pd.to_numeric(new_df['AvOtrasDrogasALUCyDISO'], errors='coerce')
    new_df['AvOtrasDrogasALUCyDISO'] = new_df['AvOtrasDrogasALUCyDISO'].map({1:'Si', 2:'No'}).astype('category')
    # new_df['EdadInicioOtrasDrogasALUCyDISO'] = pd.to_numeric(new_df['EdadInicioOtrasDrogasALUCyDISO'], errors='coerce')
    new_df['UltimoConsumoOtrasDrogasALUCyDISO'] = new_df['UltimoConsumoOtrasDrogasALUCyDISO'].astype('category')
    new_df['UltimoConsumoOtrasDrogasALUCyDISO'] = new_df['UltimoConsumoOtrasDrogasALUCyDISO'].map({0: 'Sin Informacion', 1: 'Mismo dia o anterior', 2: 'De 2 a 7 dias', 3: 'De 8 a 30 dias', 4: 'Mas de 30', 9: 'Sin Informacion'}).astype('category')
  

    new_df['ProblemasSalud'] = pd.to_numeric(new_df['ProblemasSalud'], errors='coerce')
    new_df['ProblemasSalud'] = new_df['ProblemasSalud'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasAccidentesLesiones'] = pd.to_numeric(new_df['ProblemasAccidentesLesiones'], errors='coerce')
    new_df['ProblemasAccidentesLesiones'] = new_df['ProblemasAccidentesLesiones'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasFamiliares'] = pd.to_numeric(new_df['ProblemasFamiliares'], errors='coerce')
    new_df['ProblemasFamiliares'] = new_df['ProblemasFamiliares'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasEscolares'] = pd.to_numeric(new_df['ProblemasEscolares'], errors='coerce')
    new_df['ProblemasEscolares'] = new_df['ProblemasEscolares'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasLaborales'] = pd.to_numeric(new_df['ProblemasLaborales'], errors='coerce')
    new_df['ProblemasLaborales'] = new_df['ProblemasLaborales'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasPsicologicos'] = pd.to_numeric(new_df['ProblemasPsicologicos'], errors='coerce')
    new_df['ProblemasPsicologicos'] = new_df['ProblemasPsicologicos'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ProblemasLegales'] = pd.to_numeric(new_df['ProblemasLegales'], errors='coerce')
    new_df['ProblemasLegales'] = new_df['ProblemasLegales'].map({1:'Si', 0:'No'}).astype('category')
    new_df['ConductaAntisocialDelictiva'] = pd.to_numeric(new_df['ConductaAntisocialDelictiva'], errors='coerce')
    new_df['ConductaAntisocialDelictiva'] = new_df['ConductaAntisocialDelictiva'].map({1:'Si', 0:'No'}).astype('category')
    new_df['OtrosProblemas'] = pd.to_numeric(new_df['OtrosProblemas'], errors='coerce')
    new_df['OtrosProblemas'] = new_df['OtrosProblemas'].map({1:'Si', 0:'No'}).astype('category')

    return new_df
```

En esta funcion cambiamos el tipo de dato de las varables para homologar la inforamcion, tambien modificamos las variables mediante un mapeo segun el diccionario que se puede obtener del .<span style="color: #ff9900;">sav</span>. En general esto nos ayuda a tener la informacion completa con un mismo formato y tipo de dato mutable.

```python
def Create_var(new_df):
    for val in new_df['Edad']:
        if val < 10:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '0-9'
        elif val < 15:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '10-14'
        elif val < 20:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '15-19'
        elif val < 25:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '20-24'
        elif val < 30:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '25-29'
        elif val < 35:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '30-34'
        elif val < 40:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '35-39'
        elif val >= 40:
            new_df.loc[new_df['Edad'] == val, 'Edad_quinquenal'] = '40+'  
    new_df['Edad_quinquenal'] = new_df['Edad_quinquenal'].astype('category')
  
    new_df['Migracion'] = 99
    new_df['PerteneceComunidadIndigena'] = 99
    new_df['PoblacionAfromexicanaAfroamericana'] = 99

    new_df['Año'] = new_df['FechaRegistro'].dt.year
    new_df['Mes'] = new_df['FechaRegistro'].dt.month
    new_df['Semestre'] = new_df['FechaRegistro'].dt.month.apply(lambda x: 1 if x <= 6 else 2)

    new_df['Ludopatia'] = 99
    new_df['TrastornosMentales'] = 99
    new_df['Depresion'] = 99
    new_df['Psicosis'] = 99
    new_df['Epilepsia'] = 99
    new_df['Demencia'] = 99
    new_df['Autolesion'] = 99
    new_df['Suicidio'] = 99
    new_df['Ansiedad'] = 99
    return new_df

def main():
    df = Read_data()
    Explore_data(df)
    df = Mod_data(df)
    new_df = create_new_df(df)
    new_df = Recodify_data(new_df)
    new_df = Create_var(new_df)
    return df,new_df
```

Por ultimo Creamos las variables que se necesitan para el RIECS-SM sin embargo aun faltarian las variables que se resaltan en el archivo de <span style="color: #4a86e8;">Variables.md</span>. Seguimos en espera de la instruccion por parte del ing. Carter. Como ultimo proceso en este script se crea el archivo <span style="color: #ff9900;">2)_2004_process.csv</span> con la informacion trabajada
