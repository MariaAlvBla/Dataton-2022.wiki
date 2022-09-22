<br />

Una vez que los datos han sido depositados, el SRA de NCBI crea una tabla resumen de los metadatos de la muestras (por ejemplo la localización geográfica de la muestra y el tipo de muestra) y los metadatos técnicos (por ejemplo el secuenciador utilizado) de todas las muestras incluídas en un BioProject o BioSample. Como no hay nomenclaturas estándar para muchos de los tipos de metadatos, integrar los metadatos de varios proyectos para análisis a gran escala se dificulta. Por ejemplo, la palabra amplicón puede escribirse: *amplicón*, *Amplicón* o *AMPLICÓN*, y aunque el significa es el mismo para ojos humanos, los programas computacionales los interpretan como valores diferentes.

Para el Datatón hemos creado una tabla personalizada que tiene una nomenclatura fija para las categorías que son esenciales en análisis a gran escala. Mantener esta nomenclatura estandar facilita que los investigadores compartan y combinen sus secuencias. *Este tutorial guiará a los usuarios en cómo accesar, y cómo transformar las tablas de medatadatos provenientes del Sequence Read Archive (SRA) a la nomenclatura estándar propuesta.
<br />
<br />
<br />

>## Tabla de contenidos
<br />

1. [Acceder los metadatos asociados a un BioProject](#accessing)
	1. [A partir de un código de acceso conocido](#searching)
	2. [Buscando el código de acceso en "my submissions"](#tracking)
2. [Descargar la tabla resumen de un BioProject o un BioSample](#summary)
3. [Transferir los metadatos a la tabla personalizada del Datatón](#transfering)
	1. [Abrir correctamente la tabla resumen de NCBI](#opening)
	2. [Completar la tabla personalizada](#filling)
<br />
<br />
  
>## Acceder los metadatos asociados a un BioProject <a name="accessing"></a>
<br />

Para acceder a las secuencias de ya sea un BioProject completo o un BioSample específico dentro de un BioProject, siempre es necesario accede primero al BioProject. Desde el BioProject se puede escoger si se accesan todos los **Experiments** de, ya sea, el *BioProject* o el *BioSample*. Esto se explicará con más detenimiento luego. Ir a ([**descargar la tabla resumen**](#summary)).

Acceder a las secuencias asociadas a un *BioProject* puede realizarse de dos maneras: 1) si [**recuerda el código de acceso**](#searching) y 2) si [**no recuerda el código de acceso**](#tracking). Por favor seleccione la opción que representa su caso. 
<br />
<br />

>### A partir de un código de acceso conocido <a name="searching"></a>
<br />

Para encontrar la información de acceso público de las secuencias de su *BioProject* siga estos pasos:
<br />
<br />

____
1. [**Acceda a la página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/) y escriba el **código de acceso** del *BioProject* **(PRJNA#)** que está buscando.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/search-accession.png">
<br />
<br />

____
2. De la lista que aparece, haga click en el *BioProject* correspondiente.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/select-bioproject.png">
<br />
<br />

____
3. La información de acceso público del *BioProject* aparecerá. Para encontrar la información asociada a las secuencias del *BioProject*, haga click en el ***número a la derecha de los SRA Experiments***. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/bioproject-public.png" width=80% height=80%>
<br />
<br />

Continue a la sección [**Descargar la tabla resumen de un BioProject o un *BioSample**](#summary).
<br />
<br />

>### Buscando el código de acceso en *my submissions* <a name="tracking"></a>
<br />

Para encontrar la información de acceso público de las secuencias de su *BioProject* siga estos pasos:
<br />
<br />

____
1. Luego de haber iniciado sesión en el portal de NCBI, vaya a la [**página de inicio**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Haga click en ***Submit***
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/home-submit.png">
<br />
<br />

____
3. En el *Submission Portal* haga click en ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/portal-submissions.png">
<br />
<br />

____
4. Encuentre el título que corresponde al *BioProject* de su interés y haga click en el código de acceso **(PRJNA#)**.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/my-submissions.png" width=90% height=90%>
<br />
<br />

____
5. La información de acceso público del *BioProject* aparecerá. Para encontrar la información asociada a las secuencias del *BioProject*, haga click en el ***número a la derecha de los SRA Experiments***. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/bioproject-public.png" width=80% height=80%>
<br />
<br />

Continue a la sección [**Descargar la tabla resumen de un BioProject o un BioSample**](#summary).
<br />
<br />
<br />

>## Descargar la tabla resumen de un BioProject o un BioSample <a name="summary"></a>
<br />

Siga los siguientes pasos para acceder y descargar la tabla resumen de los atributos y metadatos de las secuencas incluídas en un *BioProject* o *BioSample*.
<br />
<br />
____
1. Haga click en el nombre de cualquiera de los **Experiments** que se muestran luego de haber accedido a los **SRA Experiments** en la sección anterior.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/click-experiment.png">
<br />
<br />

____
2. En la información de acceso público del *Experiment* haga click en ***All Runs*** para, ya sea, el *BioProject* o el *BioSample* de su interés. Aún si selecciona un *Run* específico del BiopProject o BioSample, la tabla resumen incluirá la información tanto del *Experiment* seleccionado como de todos los otros *Experiments* incluídos en el mismo *BioProject* o *BioSample*.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/all-runs.png" width=80% height=80%>
<br />
<br />

____
3. Para descargar todos los *Runs* incluídos en un *BioProject* o *BioSample*, haga click en ***Metadata*** en la opción ***Total***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/download-all-metadata.png" width=90% height=90%>
<br />
<br />

____
Alternativamente puede descargar *Runs* específicos al seleccionar las casillas correspondientes a los *Runs* de su interés y haciendo click en ***Metadata*** en la opción **Selected**.
<br />
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/download-some-metadata.png" width=90% height=90%>
<br />
<br />
<br />

>## Transferir los metadatos a la tabla personalizada del Datatón <a name="transfering"></a>
<br />

Luego de haber descargado la tabla resumen de NCBI, debe abrirla utilizando [ajustes específicos](#summary), de forma que la información se muestre correctamente. Luego de haberlo abierto, 
After having opened it, some of it's data needs to be [transfered to a customized table](#filling) created for the Datathon, to ensure that all shared data has a consistent format. 

<br />

>### Opening NCBI's summary table <a name="opening">
<br />

If you followed the steps in the [previous section](#summary), you will now have a text file (.txt) with the name **SraRunTable**. Instead of opening it with a text procesor, open it with software such as  **Open Office Calc**, or **Excel**.

When using **Open Office Calc** you need to check the settings of the **Separator Options** to avoid the shifting of the column's values.

In the following picture the settings are wrong and the columns that had values with spaces on them have been separated and shifted to the right. Instead of *University of Copenhagen* in one cell it has been splitted between three columns:
<br />
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/wrong-setting.png" width=85% height=85%>
<br />
<br />

After you corrected the separation options, which will depend on the import's lenguage, the columns with values that had spaces on them shouldn't be separated anymore. In our example, now the university's full name is in one cell.
<br />
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/right-setting.png" width=90% height=90%>
<br />
<br />

>### Filling in the customized table <a name="filling"></a>
<br />
Now you can download and open the following custom table:

<br />
<br />

[**Metadata_table_Datathon.xlsx**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/)

<br />
This table includes the names of selected columns from NCBI's summary table. Please transfer only the information from these selected columns; and contact the MICODA team if you would like to add more columns to the file. Makes sure you have carefully read the instructions provided in the table before filling in the data, and keep in mind that some of the columns have drop-down menus.
