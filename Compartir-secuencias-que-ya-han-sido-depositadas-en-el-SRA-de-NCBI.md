<br />

Una vez que los datos han sido depositados, el SRA de NCBI crea una tabla resumen de los metadatos de la muestras (por ejemplo la localización geográfica de la muestra y el tipo de muestra) y los metadatos técnicos (por ejemplo el secuenciador utilizado) de todas las muestras incluídas en un BioProject o BioSample. Como no hay nomenclaturas estándar para muchos de los tipos de metadatos, integrar los metadatos de varios proyectos para análisis a gran escala se dificulta. Por ejemplo, la palabra amplicón puede escribirse: *amplicón*, *Amplicón* o *AMPLICÓN*, y aunque el significa es el mismo para ojos humanos, los programas computacionales los interpretan como valores diferentes.

Para el Datatón hemos creado una tabla personalizada que tiene una nomenclatura fija para las categorías que son esenciales en análisis a gran escala. Mantener esta nomenclatura estandar facilita que los investigadores compartan y combinen sus secuencias. *Este tutorial guiará a los usuarios en cómo accesar, y cómo transformar las tablas de medatadatos provenientes del Sequence Read Archive (SRA) a la nomenclatura estándar propuesta.
<br />
<br />
<br />

>## Tabla de contenidos
<br />

1. [Accesar los metadatos asociados a un BioProject](#accessing)
	1. [A partir de un código de acceso conocido](#searching)
	2. [Buscando el código de acceso en "my submissions"](#tracking)
2. [Descargar la tabla resumen de un BioProject o un BioSample](#summary)
3. [Transferir los metadatos a la tabla personalizada del Datatón](#transfering)
	1. [Abrir correctamente la tabla resumen de NCBI](#opening)
	2. [Completar la tabla personalizada](#filling)
<br />
<br />
  
>## Accesar los metadatos asociados a un BioProject <a name="accessing"></a>
<br />

To access the genetic data of either an entire **BioProject** or a specific **BioSample within a BioProject**, one must access the BioProject containing the data first. From the BioProject, one can choose to access all the **Experiments** of either the BioProject or the BioSample, this will be further explained below ([**jump to downloading the summary table**](#summary)).

Accessing the data associated to a **BioProject** can be achieved in two ways: 1) if you [**remember the accession code**](#searching) and 2) if you [**don't remember it**](#tracking). Please select the option that better suits your case. 
<br />
<br />

>### By searching the accession code <a name="searching"></a>
<br />

To find the public display of the genetic data of your **BioProject** follow the next steps:
<br />
<br />

____
1. [**Access NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/) and write the **accession code** of the BioProject **(PRJNA#)** you are looking for.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/search-accession.png">
<br />
<br />

____
2. Click on the correct BioProject in the displayed list.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/select-bioproject.png">
<br />
<br />

____
3. The BioProject's public information will be displayed. To find the genetic information related to the BioProject click the ***number on the right of the SRA Experiments*** 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/bioproject-public.png" width=80% height=80%>
<br />
<br />

Jump to [**Downloading the BioProject's summary table**](#summary).
<br />
<br />

>### By tracking it in "my submissions" <a name="tracking"></a>
<br />

To find the public display of the genetic data of your **BioProject** follow the next steps:
<br />
<br />

____
1. While being logged in, go to [**NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Click ***Submit***
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/home-submit.png">
<br />
<br />

____
3. At the Submission Portal click on ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/portal-submissions.png">
<br />
<br />

____
4. Find the submission with the title corresponding to the BioProject you are looking for and click the accession code **(PRJNA#)**.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/my-submissions.png" width=90% height=90%>
<br />
<br />

____
5. The BioProject public information will be displayed. To find the genetic information related to the BioProject click the ***number on the right of the SRA Experiments***
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/bioproject-public.png" width=80% height=80%>
<br />
<br />

Jump to [**Downloading the BioProject's summary table**](#summary)
<br />
<br />
<br />

>## Downloading the summary table of a BioProject or a BioSample <a name="summary"></a>
<br />

Follow these steps to access and download the summary table of the attribute and metadata information of all the genetic data included in a BioProject or BioSample.
<br />
<br />
____
1. Click at the name of any of the **Experiments** displayed after having accessed the **SRA Experiments** in the previous section.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/click-experiment.png">
<br />
<br />

____
2. At the public display of the **Experiment** click ***All Runs*** for either the **BioProject** or the **BioSample** you are interested in. If you select the Runs of the BiopProject or BioSample, the summary table will include the information of the selected experiment as well as any other experiments included in the same BioProject or BioSample.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/all-runs.png" width=80% height=80%>
<br />
<br />

____
3. To download all the runs contained in the BioProject or BioSample, click on ***Metadata*** 
at the the **Total** option.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/download-all-metadata.png" width=90% height=90%>
<br />
<br />

____
Alternatively you can download specific **Runs** by checking on the boxes corresponding to the runs you want to download, and clicking on ***Metadata*** at the the **Selected** option.
<br />
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Sharing%20already%20uploaded%20data%20images/download-some-metadata.png" width=90% height=90%>
<br />
<br />
<br />

>## Transfering metadata to the Datathon's customized table <a name="transfering"></a>
<br />

After having download NCBI's summary table, it must be opened with [specific settings](#summary) to display it's information correctly. After having opened it, some of it's data needs to be [transfered to a customized table](#filling) created for the Datathon, to ensure that all shared data has a consistent format. 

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
