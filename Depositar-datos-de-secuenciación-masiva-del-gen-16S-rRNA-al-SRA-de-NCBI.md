<br />

Este instructivo provee una guías paso a paso para depositar datos de secuenciación masiva del gen 16S en el *National Center for Biotechnology Information* (NCBI).
<br />
<br />
<br />

>## Table of contents
<br />

1. [Cómo registrarse a NCBI](#registering)
2. [Cómo acceder al *Sequence Read Archive* (SRA)](#accessingsra)
3. [Cómo depositar secuencias a SRA a través del *Submission Wizard*](#submittingwizard)
	1. [Aspectos a considerar antes de depositar secuencias](#aspects)
	2. [Depositar las secuencias](#steps)
		1. [Paso 1. *Submitter*](#submitter)
		2. [Paso 2. *General Information*](#general)
		3. [Paso 3. *Project (BioProject) information*](#bioproject)
		4. [Paso 4. *BioSample type*](#biotype)
		5. [Paso 5. *BioSample attributes*](#bioattributes)
			1. [Posibles causas de error en este paso](#errors1)
		6. [Paso 6. *SRA Metadata*](#metadata)
			1. [Recomendaciones para evitar errores comunes al depositar los metadatos](#avoiderrors)
			2. [Depositar un nuevo *BioSample* versus depositar en uno que ya existe](#newvs)
			3. [Explicación de los datos de acceso público en una muestra de SRA](#elementssra)
		7. [Paso 7. Files](#files)
			1. [Posibles causas de error o advertencia en este paso](#errors2)
		8. [Paso 8. Review and Submit](#review)
4. [Acceder una aplicación para depositar secuencias sin terminar](#unfinished)
5. [Procesando la aplicación para depositar las secuencias](#processing)
	1. [El *BioProject* está siendo revisado por el personal de NCBI](#reviewed)
	2. [El *BioProject* ha sido aceptado](#accepted)
		1. [Datos de acceso público de un *BioSample*](#publicbiosample)
		2. [Datos de acceso público de un *SRA Experiment*](#publicsra)
6. [Modificar datos que ya han sido depositados](#changing)
7. [Descargar secuencias](#downloading)
	1. [Descargar secuencias correspondientes a un código de acceso](#downloadingone)
	2. [Descargar secuencias correspondientes a varios códigos de acceso](#downloadingmore)
<br />
<br />
<br />

>## Cómo registrarse a NCBI <a name="registering"></a>
<br />
Para registrarse a NCBI siga estos pasos:
<br />
<br />

---
1. [**Acceda a la página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/) y haga click en ***Log in***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/home-login.png">
<br />
<br />

____
2. Aparecerá un menu con varias opciones para registrarse. Puede escoger cualquiera de las opciones para registrar su cuenta.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/login-options.png">
<br />
<br />
<br />

>## Cómo acceder al *Sequence Read Archive* (SRA) <a name="accessingsra"></a>
<br />

Para acceder al Sequence Read Archive (SRA) siga estos pasos:
<br />
<br />
____
1. Luego de haber iniciado sessión, , [**acceda a la página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).

<br />

____
2. Haga click en ***Submit***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/home-submit.png">
<br />
<br />

____
3. Aparecerá la página principal del *Submission Portal*. Por motivo del Datatón, ***escriba 16S rRNA*** en la barra de búsqueda y haga ***click en SRA***. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submit.png">
<br /> 
<br />

____
4. Aparecerá un página con información acerca del *Sequence Read Archive* (SRA). El SRA se especializa en datos de secuencia de alto rendimiento, incluyendo las secuencias del 16S rRNA. Haga click en ***Submit***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/sra-submit.png">
<br />
<br />
<br />

>## Cómo depositar secuencias a SRA a través del *Submission Wizard* <a name="submittingwizard"></a>
<br />

>### Aspectos a considerar antes de depositar secuencias <a name="aspects"></a>
<br />

- Si las secuencias provienen de un estudio en humanos, el consentimiento del donador es usualmente necesario.

- Cada depósito debe ser menor a 5 TB, si es más, debe hacer varios depósitos separados.

- Varios depósitos pueden estar ligados al mismo *BioProject*, por lo tanto, todas las secuencias de estos depósitos pueden ser accesados a través del código del *BioProject*.

- Cada archivo fastq debería tener un tamaño menor a 100 GB. Si aún los archivos comprimidos son más grandes de 100 GB, por favor divídalos antes de depositarlos.

<br />


>### Depositar las secuencias <a name="steps"></a>
<br />
Este proceso se lleva a cabo en varios pasos separados. Para guardar su progreso luego de completar cada paso, haga click en ***Continue***. Puede revisar o hacer cambios a los pasos previos haciendo click en las pestañas correspondientes.

En cualquier momento, luego de haber guardado su progreso, puede salir del portal de NCBI y [continuar el depósito luego](#unfinished). Si, sin embargo, hace click en el botón de ***Submit*** en el [último paso](#review), [hacer nuevos cambios va a requerir pasos adicionales](#changing). 

Puede se que en momentos en que está guardando su progreso le aparezcan mensake de error (*Error*) o de advertencia (*Warning*). Los mensajes de error describen el error que ha ocurrido y sugieren una solución. El error debe corregirse para poder continuar con el siguiente paso. Por otra parte, los mensajes de precaución previenen posibles errores, pero no deben ser corregidos necesariamente para continuar con los siguientes pasos. 

<br />


>#### Paso 1. *Submitter* <a name="submitter"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submitter.png" width=90% height=90%>
<br />
<br />

Aquí, la persona que está depositando los datos debe incluír su información profesional. Recomendamos que use su **e-mail** institucional y que escriba la información de la **institution** para la que usted trabaja.

<br />


>#### Paso 2. *General Information* <a name="general"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/general-info.png" width=80% height=80%>
<br />
<br />

El **BioProject** representa el proyecto de investigación del cual se originan las secuencias. La información que se incluye en el **Biosample** provee contexto experimental a las secuencias. Cada metagenoma, tipo de tejido, o tratamiento debe tener su propio *Biosample*; pero las réplicas biológicas y técnicas no son consideradas *BioSamples* únicos. Si las secuencias que va a depositar no están ligadas a ningún depósito previo, seleccione **No** en las categorias del *BioProject* y *BioSample* en este paso. 

*Nota: usualmente cada muestra va a tener su propio *BioSample*. Si no está seguro, es mejor que cada muestra tenga un BioSample separado.*

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/diagram.png" width=80% height=80%>
<br />
<br />

Dependiendo de sus respuestas en este paso, los siguientes pasos van a seguir uno de estos caminos:

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/pathway-map.png" width=80% height=80%>
<br />
<br />

La fecha de lanzamiento (**release date**) por defecto es inmediatamente luego del procesamiento de las muestras (**Release immediately following processing**), pero puede seleccionar un fecha específica para publicar los datos. Si no sabe la fecha exacta puede cambiarla, aún luego de haber terminado el proceso de depósito, haciendo click en la pestaña [***Manage tab*** en el *Submission Portal*](#changing).
<br />
<br />

>#### Paso 3. *Project (BioProject) information*<a name="bioproject"></a>
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/bioproject-info.png" width=80% height=80%>
<br />
<br />

En la **Public description** provea la información que mejor describe su proyecto; esta luego se mostrará como la descripción pública de su *BioProject*. Si tiene un resumen de artículo (**abstract**) o un resumen de investigación de su proyecto de investigación, debería incluírlo aquí. También recomendamos que en el **URL** añada el enlace DOI a cualquiera de sus publicación que esté relacionada con estas secuencias. 
<br />
<br />

>#### Paso 4. *BioSample type* <a name="biotype"></a>
<br />
En este paso, va a seleccionar el **Package** que mejor se ajusta al contexto de su Biosample. 
De acuerdo con el paquete que haya seleccionado, el *Submission Portal* le proporcionará un **attribute table** para [el siguiente paso](#bioattributes) que describe de la mejor manera el contexto de sus *BioSamples*.

Por motivo del Datatón, seleccione el paquete ***MIMARKS Survey related***. En el menú desplegable que aparece, seleccione el tipo de muestra que mejor se ajuste a sus datos.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-type-section.png" width=70% height=70%>
<br />
<br />

>#### Paso 5. *BioSample attributes* <a name="bioattributes"></a>
<br />

Este paso provee información del contexto de sus muestras. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-attribute.png" width=80% height=80%>
<br />
<br />

Por motivo del Datatón, seleccione ***Uploading a file using Excel format*** y utilice la siguiente tabla de Excel personalizada:
<br />
<br />

[**MIMARKS.survey.soil.5.0_Dathaton.xlsx**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/)

<br />
Por favor lea con atención las instrucciones incluídas en el excel antes de llenar la tabla. Nótese que solamente puede subir la versión del archivo de texto delimitado por tabulador (o tab-delimited text file) de la hoja de excel llamada **MIMARKS.survey.soil.5.0**.

El **sample_name** (nombre de muestra) que le dé a cada muestra en la tabla de atributos se utilizará nuevamente en la **SRA metadata table** (tabla de metadatos de las secuencias), para ligar los archivos de las secuencias a sus respectivos metadatos. Los nombres de las muestras deben ser iguales en ambos documentos de Excel para que queden ligados correctamente.

<br />

>##### Posibles causas de error en este paso <a name="errors1"></a>
<br />

***Error: Multiple BioSamples cannot have identical attributes***

<br />

**Problema**

Este error ocurre cuando, luego de haber la tabla de atributos, las muestras individuales no son distinguibles por al menos un atributo o la combinación de los atributos.
<br />

**Solución**

Asegúrse de que el valor combinado de todos los atributos es único para cada meustra biológica. Note que el nombre de la muestra (**sample name**), título de la muestra (**sample title**), y la descripción (**description**) no se utilizan para el chequeo automático de si los atributos de las muestras son distinguibles. Si este problema ocurre porque se trata de réplicas biológicas, por favor incluya un columna llamada *replicates* y asignele códigos diferentes a cada réplica.

<br />

***Error: Multiple BioSamples cannot have identical attributes***

<br />

**Problema**

Este error puede ocurrir si está intentando depositar secuencias que han sido depositadas previamente en NCBI; y el *Submission Portal* está previniendo que deposite archivos duplicados.
<br />

**Solución**

Si desea incluír un *BioSample* que ya existe en el nuevo *BioProject* regrese a la [pestaña *General Info*](#general) y seleccione ***Yes*** a la pregunta *Did you already register BioSamples for this data set?*. El *SRA Submission Wizard* se saltará los pasos del [tipo](#biotype) y [attributos](#bioattributes) del *BioSample*.
<br />

Si está utilizando la tabla [**SRA_metadata_Datathon.xlsx**, en el paso SRA metadata](#metadata), debe cambiar el nombre de la primera columna de **sample_name** a **biosample_accession**. De esa forma podrá añadir los códigos de acceso de los *BioSamples (SAMN#)* para ligar los archivos de las nuevas secuencias a los *Biosamples* pre existentes, y así inluirlos en el nuevo *BioProject*. 
<br />
<br />

Para encontrar los códigos de acceso de *BioSamples* que registró previamente, vaya al [Submission Portal](#accessingsra) y siga estos pasos: 
<br />
<br />

____
1. Haga click en ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submissions.png">
<br />
<br />

____
2. Haga click en ***objects*** en la sección de *BioSample* del *BioProject* (estos son los *BioSamples* pre existentes que fueron creados o registrados dentro de un *BioProject* anteriormente). 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/my-submissions.png">
<br />
<br />

>#### Paso 6. SRA Metadata<a name="metadata"></a>
<br />

The SRA metadata describes the technical aspects of each sequencing experiment: the sequencing libraries, preparation techniques, and the names of the data files. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/sra-metadata.png" width=80% height=80%>
<br />
<br />

For the **Datathon**, select ***Uploading a file using Excel format*** and use the following customed Excel table:
<br />
<br />

[**SRA_metadata_Datathon.xlsx**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/)

<br />
Please read the instructions included in the spreadsheet carefully before filling in the values. You can only upload the tab-delimited text file version of the spreadsheet **SRA data**. If working in Excel, export that spreadsheet as a tab-delimited file. 

When submitting the project, SRA **Experiment** captures the unique combination of techniques that was used to sequence a particular sample (i.e., each combination of **library + sequencing strategy + layout + instrument model** represents a different experiment). 
_Note: most often, all samples within a project will be sequenced using the same combination of techniques, and will thus belong to a single Experiment. The most common exception is when two gene regions (e.g., 16S rRNA and ITS) are sequenced for the same project. 

<br />

>##### Recommendations to avoid common errors when submitting SRA metadata <a name="avoiderrors"></a>
<br />

- Paired-end data files (forward/reverse) must be listed together in the same **Run** (in the case of the spreadsheet in the same row) for the two files to be correctly processed as paired-end. All data files listed in a **Run** will be merged into a single **sra archive file**. Therefore, files from different samples or experiments should not be grouped in the same **Run**.

- File name(s) for the **Experiments** shouldn’t contain any sensitive information, because they will appear publicly on the Google and AWS clouds.

- Avoid submitting duplicated files because the Portal does not accept this, and such files may be suppressed without warning.

<br />

>##### Submitting new sequence data vs submitting new metadata to already existing ones <a name="newvs"></a>
<br />
When submitting new BioSamples, during the [BioSample attributes step](#bioattributes), a specific name for each sample is assigned in the **sample_name** column of the [**MIMARKS.survey.soil.5.0_Dathaton.xlsx** file](#bioattributes). In the SRA Metadata step, in the [**SRA_metadata_Dathaton.xlsx** spreadsheet](#metadata), the **sample_name** must match that given to the new BioSample, to correctly link the sequence data to the metadata.
<br />
<br />

>##### Explanation of the elements of a public display for each Sample in the SRA<a name="elementssra"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-long.png">
<br />
<br />

>#### Step 7. Files <a name="files"></a>
<br />

In this step, you will upload the files listed in the [**SRA Metadata excel file**](#metadata). Files can be compressed using gzip or bzip2 and may be submitted in a _tar archive, but archiving and/or compressing your files is not required. Uploading zip files is not permitted. If you are uploading a tar archive, list each file name within the archive, not the archive's name.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/uploading-files.png">
<br />
<br />

We recommend you use the ***Web browser upload via HTTP or Aspera Connect plugin*** option to upload the files unless you have more than 10 GB of data or more than 300 files to upload at once.

We recommend you select ***Autofinish submission*** once the files have been successfully uploaded. Take into consideration that depending on the size and number of files,  uploading may take from several minutes to a few hours. 

Don’t forget to press ***Continue*** to save your progress. Otherwise, you have to upload the files again.
<br />
<br />

>##### Possible Errors or Warnings at this step <a name="errors2"></a>
<br />

***Warning: You uploaded one or more extra files that are not in your Metadata table***

<br />

**Problem**

You have uploaded files not listed in your SRA Metadata template. 
<br />

**Solution**

If you do not intend to include these files in your SRA submission, click ***Continue***. All files not included in the SRA Metadata will be ignored. If you intend to include these files in your SRA submission, return to the [SRA Metadata step](#metadata) and update their names.

<br />

***Error: Some files are missing. Upload missing files or fix metadata table***

<br />

**Problem**

The program does not find all files listed in the SRA Metadata table in your submission folder.
<br />

**Solution**

Upload files that are reported missing. Also, check that the filenames are listed in your metadata table, and make sure that the file extensions (.fq, .fastq, .sff, etc.) exactly match those of the files you want to upload. In the latter case, go back to the [SRA Metadata tab](#metadata), delete your metadata file and upload a new one with the correct filenames. Click ***Continue***. 

<br />

***Error: File <filename> is corrupted. Please re-upload the file...***

<br />
	
**Problem**

This Error occurs either because you have corrupt files on your side or the files became corrupted during transfer. 
<br />

**Solution**
	
Re-upload the files that were reported corrupt. For this, click the Fix button and follow the instructions. The filenames must be the same. Before re-uploading,  check the files for integrity on your side. If the gzip utility reported an error,  find and upload an uncorrupted version of this file before proceeding. If the file is OK, you can re-upload it.
<br />
<br />
	
>#### Step 8. Review and Submit <a name="review"></a>
<br />
	
During this step, you can review your submission's summary and make sure that everything is correct. You can still return to and change any step of your submission at this stage by clicking on the corresponding tabs at the top.

<br />
	
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submission-finished.png">
<br />
<br />
	
Click ***Submit*** when you are sure everything is correct. After submitting, future changes to the BioProject are limited or can only be achieved by contacting NCBI's service desk.
	
If, on the other hand, you want to delete the whole submission click ***Delete submission***. This is the last chance to delete the submission without emailing NCBI’s service desk.
<br />
<br />
<br />
	
>## Accessing an unfinished submission <a name="unfinished"></a>
<br />
To access an unfinished submission follow the next steps:
<br />
<br />

---
1. While logged in, go to [**NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Click ***Submit***
<br />

____
3. In the Submission Portal click on ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submissions.png" width=80% height=80%>
<br />
<br />

____
4. Find the submission with the ***Unfinished Status*** that has the title of the submission or the **submission ID (SUB#)** you are looking for.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/unfinished-submission.png">
<br />
<br />
<br />

>## Processing  the submission<a name="processing"></a>
<br />

>### The Project is being reviewed by NCBI’s staff<a name="reviewed"></a>
<br />

Once submitted, your submission will be queued for processing, and you will likely get feedback within 24 hours. If submitting through the SRA Wizard, you will receive feedback from the Wizard first.

If your submission was successfully registered, you will receive the following email. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-1.png">
<br />
<br />

The project number you have been given **(PRJ#)** is permanent and unique,  but it will not appear to other users until NCBI's staff has fully processed it. We kindly ask you to provide the project number for the **Dathaton's database**.
<br />
<br />

>### The Project has been accepted<a name="accepted"></a>
<br />
	
After the submitted data has been processed, you will receive the following email.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-2.png">
<br />
<br />

Once the Project has been accepted, when someone searches for your project, the following information will be displayed.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/seach-prj.png">
<br />
<br />

>#### Public display and searchable elements of a BioSample<a name="publicbiosample"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-public.png">
<br />
<br />

The **BioSample (SAMN#)** is the identifier of specific Biosamples.
Clicking on ***Retrieve all samples from this project*** allows you to see all the other BioSamples associated with the BioProject.
<br />
<br />

>### Public display and searchable elements of a SRA Experiment<a name="publicsra"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-short.png">
<br />
<br />
	
The marked elements are:
<br />

- **Experiment (SRX#)**: identifier of instrument and library information of a specific sample (SRS#).

- **Study (SRP#)**: identifier of a study within a BioProject.

- **Sample (SRS#)**: identifier of a sample of sequence data.

- **Run (SRR#)**: identifier of the data file(s) derived from sequencing a library described by the associated Experiment.
<br />
<br />

>## Changing a submission<a name="changing"></a>
<br />

Follow the next steps:
<br />
<br />
____
1. While being logged in, go to [**NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Click ***Submit***
<br />

____
3. At the Submission Portal click on ***Manage data***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-manage.png" width=80% height=80%>
<br />
<br />

____
4. Select the **BioProject (PRJNA#)** you want to update. You can also filter it by BioSamples at the ***BioSample tab*** or by Experiments at the ***SRA tab***. With these other filtering options, the data shown by the Data Manager actually can't be edited. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/click-manage-data.png" width=80% height=80%>
<br />
<br />

The BioProject’s managing page allows you to:
<br />
	
- ***Edit*** fields that were written during the submission.
	
- ***Add*** information that was not written during the submission.
	
- ***Edit*** most fields of the SRA Metadata. You have to check the boxes for the Experiments you want to modify first.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/manage-data.png" width=80% height=80%>
<br />
<br />

If you want to add more data to an existing BioProject or Biosample, [create a new SRA submission](#accessingsra) and enter the accession number of the BioProject **(PRJNA#)** or the Biosample **(SAMN#)** when asked. This will ensure that the new data is linked to the existing BioProject.

If you want to change the attributes or withdraw a BioProject or BioSample that has already been submitted and not necessarily accepted, you have to contact bioprojecthelp@ncbi.nlm.nih.gov or biosamplehelp@ncbi.nlm.nih.gov for assistance in updating your BioProject or BioSample submission respectively.

A Submission represents a discrete act of depositing data (a transaction). The submission has a temporary non-public ID as a **SUB#**. You cannot add more data to a completed submission. To update a submission, contact sra@ncbi.nlm.nih.gov.

After the **Run** is fully loaded, neither its files can be replaced, nor filenames can be changed. You will have to submit new files in a separate submission using [existing BioProject and BioSample accessions](#general) and request withdrawal of the **Run** containing the old files.
<br />
<br />
<br />

>## Downloading data<a name="downloading"></a>	
<br />

>### Downloading data corresponding to a project <a name="downloadingone"></a>
<br />

As we have seen, NCBI supports the inclusion of exhaustive metadata when uploading data. To download all sequence data corresponding to a specific project or accession number, we recommend using the portal from the European Bioinformatics Institute as part of the European Molecular Biology Laboratory [**(EMBL-EBI)**](https://external.ink?to=https://www.ebi.ac.uk/). For this you would have to follow the next steps:
<br />
<br />

____
1. Access [**EMBL-EBI's homepage**](https://external.ink?to=https://www.ebi.ac.uk/)
<br />

____
2. Write the accession code of the BioProject, BioSample, or SRA you are interested in, and click ***Search***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/european-portal-search.png">
<br />
<br />

____
3. Scroll down and select the entry corresponding to the accession number you were looking for.
<br />

____
4. A shortened version of the metadata will be shown, as well as the files belonging to this accession number. For accessing the file's download option, scroll to the right at the sections with the list of files.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/dowload-ebi.png">
<br />
<br />

____
5. Click ***Download All*** if you want to dowload all the **Experiments (SRR)** under this accession number. If you want to dowload only specific Experiments, select the corresponding check-boxes and click ***Download selected files***
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/ebi-download-scroll.png">
<br />
<br />
	
>### Downloading data corresponding to several accession numbers<a name="downloadingmore"></a>
<br />
To download large amounts of SRA data we recommend you use the [**SRA Toolkit**](https://external.ink?to=https://github.com/ncbi/sra-tools/wiki).

