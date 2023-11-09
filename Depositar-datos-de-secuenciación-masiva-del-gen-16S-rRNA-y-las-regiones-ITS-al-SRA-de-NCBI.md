<br />

Este instructivo provee una guía paso a paso para depositar datos de secuenciación masiva del gen 16S rRNA y las regiones ITS en el *National Center for Biotechnology Information* (NCBI).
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
4. [Acceder un depósito sin terminar](#unfinished)
5. [Procesando el depósito de las secuencias](#processing)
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

Se 
Para acceder al Sequence Read Archive (SRA) siga estos pasos:
<br />
<br />
____
1. Luego de haber iniciado sesión, , [**acceda a la página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).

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
**Escriba 16S rRNA aún si está depositando datos de secuenciación masiva de ITS, ya que si escribe ITS lo va a dirigir al GenBank, el cual no es un portal adecuado para depositar secuencias no ensambladas**
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submit.png">
<br /> 
<br />

____
4. Aparecerá un página con información acerca del *Sequence Read Archive* (SRA). Haga click en ***Submit***.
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

- Cada archivo fastq, que desea depositar, debe tener un tamaño menor a 100 GB. Si aún los archivos comprimidos son más grandes que 100 GB, por favor divídalos antes de depositarlos.

<br />


>### Depositar las secuencias <a name="steps"></a>
<br />

Este proceso se lleva a cabo mediante varios pasos separados. Para guardar su progreso luego de completar un paso, haga click en ***Continue***. Puede revisar o hacer cambios a los pasos previos haciendo click en las pestañas correspondientes.

En cualquier momento, luego de haber guardado su progreso, puede salir del portal de NCBI y [continuar el depósito luego](#unfinished). Si, sin embargo, hace click en el botón de ***Submit*** en el [último paso](#review), [hacer nuevos cambios va a requerir pasos adicionales](#changing). 

Puede se que en momentos en que está guardando su progreso le aparezcan mensajes de error (*Error*) o de advertencia (*Warning*). Los mensajes de error describen el error que ha ocurrido y sugieren una solución. El error debe corregirse para poder continuar con el siguiente paso. Por otra parte, los mensajes de precaución previenen posibles errores, pero no deben ser corregidos necesariamente para continuar con los siguientes pasos. 

<br />


>#### Paso 1. *Submitter* <a name="submitter"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submitter.png" width=90% height=90%>
<br />
<br />

Aquí, la persona que está depositando los datos debe incluir su información profesional. Recomendamos que use su **e-mail** institucional y que escriba la información de la **institución (institution)** para la que usted trabaja.

<br />


>#### Paso 2. *General Information* <a name="general"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/general-info.png" width=80% height=80%>
<br />
<br />

El ***BioProject*** representa el proyecto de investigación del cual se originan las secuencias. La información que se incluye en el ***BioSample*** provee contexto experimental a las secuencias. Cada metagenoma, tipo de tejido, o tratamiento debe tener su propio *Biosample*; pero las réplicas técnicas no son consideradas *BioSamples* únicos. Si las secuencias que va a depositar no están ligadas a ningún depósito previo, seleccione **No** en las categorias del *BioProject* y *BioSample* en este paso. 

*Nota: Usualmente cada muestra va a tener su propio BioSample. Si las muestras son réplicas técnicas, es decir, varias secuencias del mismo ADN, estas forman parte de un mismo BioSample. En la mayoría de los casos, si no está seguro, es mejor que cada muestra tenga un BioSample separado.*
<br />

<img src="https://github.com/MariaAlvBla/Dataton-2022/blob/main/First%20time%20upload%20images/diagram.png" width=80% height=80%>
<br />
<br />

Dependiendo de sus respuestas en este paso, los siguientes pasos van a seguir uno de estos caminos:

<br />

<img src="https://github.com/MariaAlvBla/Dataton-2022/blob/main/First%20time%20upload%20images/pathway-map-spa.png" width=95% height=95%>
<br />
<br />

La fecha de lanzamiento (**release date**) por defecto es inmediatamente luego del procesamiento de las muestras (**Release immediately following processing**), pero puede seleccionar un fecha específica para publicar los datos. Si no sabe la fecha exacta puede cambiarla aún luego de haber terminado el proceso de depósito, haciendo click en la pestaña [***Manage tab*** en el *Submission Portal*](#changing).
<br />
<br />

>#### Paso 3. *Project (BioProject) information*<a name="bioproject"></a>
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/bioproject-info.png" width=80% height=80%>
<br />
<br />

En la **Public description** provea la información que mejor describe su proyecto; esta luego se mostrará como la descripción pública de su *BioProject*. Si tiene un resumen de artículo (**abstract**) o un resumen de su proyecto de investigación, debería incluirlo aquí. También recomendamos que en el **URL** añada el enlace DOI de cualquiera de sus publicaciones que esté relacionada con estas secuencias. 
<br />
<br />

>#### Paso 4. *BioSample type* <a name="biotype"></a>
<br />

En este paso, normalmente se selecciona el **Package** que mejor se ajusta al contexto de su Biosample. De acuerdo con el paquete que haya seleccionado, el *Submission Portal* le proporcionaría un **attribute table** para [el siguiente paso](#bioattributes).

Por motivo del Datatón, hemos creado una tabla personalizada para homogenizar la forma es que se escriben los valores en las tablas. Nuestra tabla fue creada a partir de una tabla dada por NCBI cuando se seleccionan las opciones que se muestran en la siguiente figura. Primero seleccione el paquete ***MIMARKS Survey related***. Luego, en el menú desplegable, seleccione el tipo de muestra ***soil***.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-type-section.png" width=70% height=70%>
<br />
<br />

Si sus muestras no provienen de suelos y considera que a nuestra tabla personalizada le faltan algunas categorías necesarias para describir su tipo de muestra, puede seleccionar el *BioSample type* que mejor describe sus muestras. Luego, puede comparar las columnas de la tabla dada por NCBI y las de la tabla personalizada y añadir las columnas que son obligatorias para el Datathon, pero que no están incluídas en la tabla de NCBI. Las columnas obligatorias están marcadas con verde y naranja en nuestra tabla personalizada.

Si hace esto, en las columnas obligatorias, por favor escriba sólo los "valores aceptados" que están especificados en la pestaña de la clave que se encuentra en la tabla personalizada. Asegúrese de escribir los valores exactamente como aparecen en la tabla personalizada. De esta forma es posible mantener un formato homogeneo para todos los datos compartidos durante el Datatón.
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

[**MIMARKS.survey.soil.5.0_Dataton.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/Dataton-2022/tree/main/Tablas) *Esta tabla contiene Macros de Excel, y para que funcionen, deben ser habilitados manualmente. Para ello, antes de abrir la tabla, abra las **Propiedades** del archivo, y en la pestaña **General**, en la sección **Seguridad**, marque la casilla **Desbloquear**.

<br />

Por favor lea con atención las instrucciones incluídas en el excel antes de llenar la tabla. Nótese que para subir la tabla NCBI, debe borrar la hoja llamada _"Clave"_, y guardar el archivo en formato **.xlsx**. Tome en cuenta que al exportar la hoja de excel no es necesario borrar las filas con instrucciones.

El nombre de muestra (**sample_name**) que le dé a cada muestra en la tabla de atributos se utilizará nuevamente en la tabla de metadatos de las secuencias (**SRA metadata table**), para ligar los archivos de las secuencias a sus respectivos metadatos. Los nombres de las muestras deben ser iguales en ambos documentos de Excel para que queden ligados correctamente.

Si quiere incluir sus secuencias en la base de datos de MiCoDa, por favor envíe la tabla que tabla MIMARKS.survey.soil.5.0_Dathaton.xlsm que completó para este depósito a contact.micoda@gmail.com. Antes de enviarlo, modifique el nombre de la tabla de forma que incluya los apellidos de los primeros tres autores de los datos; de esta forma "Apellido autor 1_Apellido autor 2_Apellido autor 3_MIMARKS.survey.soil.5.0_Dathaton.xlsm". En el correo también debe incluir los nombres completos y los emails de cada autor.

<br />

>##### Posibles causas de error en este paso <a name="errors1"></a>
<br />

***Error: Multiple BioSamples cannot have identical attributes***

<br />

**Problema**

Este error ocurre cuando, luego de haber completado la tabla de atributos, las muestras individuales no son distinguibles por al menos un atributo o la combinación de los atributos.
<br />

**Solución**

Asegúrse de que el valor combinado de todos los atributos sea único para cada muestra biológica. Note que el nombre de la muestra (**sample name**), título de la muestra (**sample title**), y la descripción (**description**) no se utilizan para el chequeo automático de si los atributos de las muestras son distinguibles. De ser necesario, puede agregar columnas nuevas que le permitan diferencias las muestras. Si este problema ocurre porque se trata de réplicas biológicas, por favor incluya un columna llamada *replicates* y asígnele códigos diferentes a cada réplica. Si, por el contrario, se trata de réplicas técnicas, estas van en un solo BioSample y las réplicas se colocan en una misma fila de la tabla que se utiliza [en el paso SRA metadata](#metadata).

<br />

***Error: These samples have the same Sample Names and identical attributes***

<br />

**Problema**

Este error puede ocurrir si está intentando depositar secuencias que ya han sido depositadas previamente en NCBI; y el *Submission Portal* está previniendo que deposite archivos duplicados. El portal detecta las secuencias duplicadas a través del nombre de los archivos.
<br />

**Solución**

En el caso de que quiera depositar nuevas secuencias a *BioSamples* previamente depositados, regrese a la [pestaña *General Info*](#general) y seleccione _Yes_ a la pregunta _Did you already register BioSamples for this data set?_. El *SRA Submission Wizard* se saltará los pasos del [tipo](#biotype) y [attributos](#bioattributes) del *BioSample*. [En el paso SRA metadata](#metadata), debe utilizar la tabla [**SRA_metadata_Dataton_ES_previous biosamples.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/Dataton-2022/blob/main/Tablas/Already%20uploaded%20BioSamples/SRA_metadata_Dataton_ES_previous%20biosamples.xlsm). Allí se agregan los códigos de acceso de los *BioSamples (SAMN#)* a la columna **biosample_accession** para ligar los archivos de las nuevas secuencias a los *Biosamples* preexistentes. *Esta tabla contiene Macros de Excel, y para que funcionen, deben ser habilitados manualmente. Para ello, antes de abrir la tabla, abra las **Propiedades** del archivo, y en la pestaña **General**, en la sección **Seguridad**, marque la casilla **Desbloquear**.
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
2. Haga click en ***objects*** en la sección de *BioSample* del *BioProject*. Estos son los *BioSamples* preexistentes que fueron creados o registrados dentro de un *BioProject* anteriormente. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/my-submissions.png">
<br />
<br />

>#### Paso 6. SRA Metadata<a name="metadata"></a>
<br />

La *SRA metadata* describe los aspectos técnicos de cada experimento de secuenciación: la librerías de secuenciación, las técnicas de preparación y los nombres de los archivos.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/sra-metadata.png" width=80% height=80%>
<br />
<br />

Por motivo del **Datatón**, seleccione ***Uploading a file using Excel format*** y use la siguiente tabla de excel personalizada:
<br />
<br />

[**SRA_metadata_Dataton.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/Dataton-2022/tree/main/Tablas) *Esta tabla contiene Macros de Excel, y para que funcionen, deben ser habilitados manualmente. Para ello, antes de abrir la tabla, abra las **Propiedades** del archivo, y en la pestaña **General**, en la sección **Seguridad**, marque la casilla **Desbloquear**.
<br />

Por favor lea con detenimiento las intrucciones incluídas en la tabla antes de llenar los valores. Nótese que solamente puede subir la versión del archivo de texto delimitado por tabulador (o *tab-delimited text file*) de la hoja de excel llamada **SRA data**. Si esto no funciona, puede intentar subir el documento de Excel tras haber borrado las hojas que no son **SRA data** y haber guardado el archivo como xslx. 

Cuando se deposita un proyecto, el **SRA Experiment** muestra la combinación única de técnicas que fue utilizada para secuenciar una muestra en particular (p. ej., cada combinación de **library + sequencing strategy + layout + instrument model** representa un experimento diferente). Si dos de sus secuencies tienen valores exactamente iguales en estas columnas, es una clara indicación de que son réplicas técnicas y deben ir en una misma fila.

*Nota: la mayoría del tiempo todas las muestras dentro de un proyecto se secuencian utilizando las mismas técnicas y por lo tanto pertenecen a un único Experimento. La excepción más común es cuando dos regiones de un gen (p. ej., 16S rRNA y ITS) son secuenciadas para el mismo proyecto.*

Si quiere incluir sus secuencias en la base de datos de MiCoDa, por favor envíe la tabla que tabla SRA_metadata_Datathon.xlsm que completó para este depósito a contact.micoda@gmail.com. Antes de enviarla, modifique el nombre de la tabla de forma que incluya los apellidos de los primeros tres autores de los datos; de esta forma "Apellido autor 1_Apellido autor 2_Apellido autor 3_SRA_metadata_Datathon.xlsm". En el correo también debe incluir los nombres completos y los emails de cada autor.

<br />

>##### Recomendaciones para evitar errores comunes al depositar los metadatos <a name="avoiderrors"></a>
<br />

- Archivos de datos de extremos emparejados (*paired-end*), tanto hacia adelante (*forward*) como inversos, (*reverse*) deben colocarse juntos en la misma leída (**Run**) para que los dos archivos se procesen correctamente como una sola leída. Esto se logra colocando el archivo hacia adelante y el inverso en la misma fila de la hoja de Excel. Todos los archivos que hayan sido registrados bajo un mismo **Run** se combinarán para formar un solo **sra archive file**. Por lo tanto, archivos de diferentes muestras o experimentos no debería agruparse en el mismo **Run**.

- El nombre de el(los) archivo(s) para los **Experiments** no deben incluir ninguna información sensible porque aparecerán publicamente en la nube the Google y AWS.

- Evite depositar archivos duplicados porque el portal no lo permite y dichos archivos pueden ser borrados sin previo aviso.

<br />

>##### Depositar un nuevo *BioSample* versus depositar en uno que ya existe <a name="newvs"></a>

<br />

Cuando deposite nuevos *BioSamples* durante el [paso *BioSample attributes*](#bioattributes), un nombre específico para cada muestra es asignado en la columna **sample_name** del [archivo **MIMARKS.survey.soil.5.0_Dataton.xlsm**](#bioattributes). En el paso *SRA Metadata*, en la [tabla **SRA_metadata_Dathaton.xlsm**](#metadata), el **sample_name** debe corresponder con el que se le dió al nuevo *BioSample* para ligar correctamente las secuencias a los metadatos.

Si, por otra parte, quiere depositar secuencias a *BioSamples* preexistentes, [en el paso SRA metadata](#metadata), debe utilizar la tabla [SRA_metadata_Dataton_ES_previous biosamples.xlsm](https://external.ink?to=https://github.com/MariaAlvBla/Dataton-2022/blob/main/Tablas/Already%20uploaded%20BioSamples/SRA_metadata_Dataton_ES_previous%20biosamples.xlsm). En esta tabla, se deben agregar los códigos de acceso de los *BioSamples (SAMN#)* a la columna biosample_accession para ligar los archivos de las nuevas secuencias a los *BioSamples* preexistentes, y así incluirlos en el nuevo *BioProject*. Cómo encontrar los códigos de acceso de *BioSamples* se explicó en el [paso 4](#errors1). *Esta tabla contiene Macros de Excel, y para que funcionen, deben ser habilitados manualmente. Para ello, antes de abrir la tabla, abra las **Propiedades** del archivo, y en la pestaña **General**, en la sección **Seguridad**, marque la casilla **Desbloquear**.

<br />
<br />

>##### Explicación de los datos de acceso público en una muestra de SRA<a name="elementssra"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-long.png">
<br />
<br />

>#### Paso 7. Files <a name="files"></a>
<br />

En este paso va a subir los archivos especificados en el [**documento de excel del SRA Metadata**](#metadata). Los archivos pueden comprimirse utilizando gzip or bzip2 y pueden depositarse como archivos *tar*, pero comprimir los archivos no es obligatorio. Subir archivos con formato zip no se permite. Si sube una carpeta comprimida *tar*, debe especificar el nombre de cada archivo dentro de la carpeta, no el nombre del folder.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/uploading-files.png">
<br />
<br />

Recomendamos que utilice la opción ***Web browser upload via HTTP or Aspera Connect plugin*** para subir los archivos; a menos que tenga más de 10 GB en archivos, o más de 300 archivos para subir a la vez.

Además, recomendamos que seleccione ***Autofinish submission*** una vez que los archivos se han terminaron de subir. Tome en consideración que dependiendo del tamaño y el número de archivos, este proceso puede durar desde un par de minutos o varias horas. 

No olvide hacer click en ***Continue*** para guardar su proceso. Si no lo hace y cierra el navegador o cambia de pestaña tendrá que volver a subir los archivos.
<br />
<br />

>##### Posibles causas de error o advertencia en este paso <a name="errors2"></a>
<br />

***Warning: You uploaded one or more extra files that are not in your Metadata table***

<br />

**Problema**

Ha subido archivos que no están indicados en su excel *SRA Metadata*. 
<br />

**Solución**

Si no pretende incluir estos archivos un este depósito, haga click en **Continue**. Todos los archivos que no estén en la lista del *SRA Metadata* serán ignorados. Si, por otro lado, quiere incluir estos archivos, regrese al [paso *SRA Metadata*](#metadata) y corrija o agregue los nombres de los archivos que no fueron reconocidos.

<br />

***Error: Some files are missing. Upload missing files or fix metadata table***

<br />

**Problema**

El programa no encuentra todos los archivos cuyos nombres han sido incluídos en la tabla del *SRA Metadata table*.
<br />

**Solución**

Suba los archivos que están reportados como perdidos. Además, revise que los nombres de los archivos (*filenames*) , incluídas las extensiones (.fq, .fastq, .sff, etc.), que están en su tabla de metadatos corresponden a las de los archivos que quiere subir. Si el problema yace en el nombre de los archivos, regrese a la [pestaña de *SRA Metadata*](#metadata), borre su archivo de texto y suba una nueva versión en que haya corregido los nombres de los archivos.

<br />

***Error: File <filename> is corrupted. Please re-upload the file...***

<br />
	
**Problema**

Este error ocurre ya sea porque alguno de sus archivos está corrupto o el archivo se corrompió durante la transferencia.
<br />

**Solución**
	
Vuelva a subir los archivos que fueron reportados como corruptos. Para esto, haga click en el botón *Fix* y siga las instrucciones para subir de nuevo los archivos. Asegúrese de que los nombres de los archivos que va a subir son iguales a los de los originales.
<br />
<br />
	
>#### Paso 8. Review and Submit <a name="review"></a>
<br />
	
En este paso puede revisar el resumen de su depósito y asegurarse de que todo está correcto. En este punto todavía puede regresar y cambiar cualquier paso de su depósito haciendo click en la pestaña correspondiente.

<br />
	
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submission-finished.png">
<br />
<br />
	
Haga click en ***Submit*** cuando está seguro de que todo está correcto. Luego de haber depositado los datos, los cambios que se le pueden hacer al *BioProject* son limitados o sólo se pueden realizar contactando al servicio de atención al cliente de NCBI.
	
Si, por otra parte, quiere borrar el depósito, haga click en ***Delete submission***. Esta es la última oportunidad que tendrá para borrar el depósito sin tener que contactar al servicio de atención al cliente de NCBI.
<br />
<br />
<br />
	
>## Acceder un depósito sin terminar <a name="unfinished"></a>
<br />
Para acceder a un depósito sin terminar siga estos pasos:
<br />
<br />

---
1. Luego de haber iniciado sesión, vaya a [**la página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Haga click en ***Submit***
<br />

____
3. En el *Submission Portal* haga click en ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submissions.png" width=80% height=80%>
<br />
<br />

____
4. Encuentre el depósito que diga ***Unfinished*** y que tiene el título del *BioProject* o el *submission ID (SUB#)* que está buscando.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/unfinished-submission.png">
<br />
<br />
<br />

>## Procesando el depósito de las secuencias<a name="processing"></a>
<br />

>### El *BioProject* está siendo revisado por el personal de NCBI<a name="reviewed"></a>
<br />

Una vez depositado, el depósito será procesado automáticamente. Probablemente recibirá retroalimentación a más tardar 24 horas luego de haber realizado el depósito.

Si su depósito se registró correctamente recibirá el siguiente correo electrónico: 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-1.png">
<br />
<br />

El código del *BioProject* que se le otorgue será permanente y único, pero no le aparecerá a otros usuarios hasta que el personal de NCBI lo haya terminado de procesar. Si desea que su *BioProject* esté incluído en la **base de datos del Datatón**, indíquenos el código de acceso que se le ha otorgado (PRJNA#).
<br />
<br />

>### El *BioProject* ha sido aceptado <a name="accepted"></a>
<br />
	
Luego de que los datos depositados hayan terminado de ser procesados, recibirá el siguiente correo electrónico:

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-2.png">
<br />
<br />

Una vez que el *BioProject* ha sido aceptado, cuando alguien lo busque en la base de datos de NCBI, aparecerá la siguiente información:

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/seach-prj.png">
<br />
<br />

>#### Datos de acceso público de un *BioSample*<a name="publicbiosample"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-public.png">
<br />
<br />

El **BioSample (SAMN#)** es un código de identificación de *BioSamples* específicos. Hacer click en ***Retrieve all samples from this project*** le permite ver todos los otros *BioSamples* asociados al *BioProject*.
<br />
<br />

>### Datos de acceso público de un *SRA Experiment*<a name="publicsra"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-short.png">
<br />
<br />
	
Los elementos marcados son:
<br />

- **Experiment (SRX#)**: código de identificación del instrumento y la información de la librería de una muestra específica (SRS#).

- **Study (SRP#)**: código de identificación de un estudio dentro de un *BioProject*.

- **Sample (SRS#)**: código de identificación de una muestra de secuencias.

- **Run (SRR#)**: código de identificación the archivos derivados al secuenciar una librería descrita por el *Experiment* asociado.
<br />
<br />

>## Modificar datos que ya han sido depositados<a name="changing"></a>
<br />

Si desea modificar depósitos anteriores, siga estos pasos:
<br />
<br />
____
1. Luego de haber iniciado sesión vaya a la [**página de inicio de NCBI**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Haga click en ***Submit***
<br />

____
3. En el *Submission Portal* haga click en ***Manage data***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-manage.png" width=80% height=80%>
<br />
<br />

____
4. Seleccione el **BioProject (PRJNA#)** que quiere corregir. En este buscador también puede filtrar por **BioSamples en la pestaña de BioSample** o por **Experiments en la pestaña de SRA**. Desafortunamente si utiliza los últimos dos filtros, la información presentada por el Data Manager no es editable. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/click-manage-data.png" width=80% height=80%>
<br />
<br />

La página de edición del *BioProject* permite lo siguiente:
<br />

- ***Editar (Edit)*** campos que fueron escritos durante el proceso de depósito.
	
- ***Añadir (Add)*** información que no fue escrita durante el proceso de depósito.
	
- ***Editar (Edit)*** la mayoría de campos del *SRA Metadata*. Debe seleccionar los *Experiments* que quiere modificar primero.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/manage-data.png" width=80% height=80%>
<br />
<br />

Si quiere añadir más secuencias a un *BioProject* o *Biosample* preexistentes, [cree un nuevo depósito](#accessingsra) e indique el código de acceso del *BioProject (PRJNA#)* o *Biosample (SAMN#)*, al que quiere ligar las nuevas secuencias en el [paso 2](#general). 

Si quiere cambiar los atributos o eliminar un *BioProject* or *BioSample* que ya ha sido depositado, pero que no necesariamente ha sido aceptado, debe contactar a bioprojecthelp@ncbi.nlm.nih.gov o biosamplehelp@ncbi.nlm.nih.gov en el caso de depósitos de *BioProjects* y *BioSamples* respectivamente.

Luego de que un **Run** se ha cargado, ni los archivos ni los nombres de los archivos se pueden cambiar. Si quiere cambiarlos debe depositar nuevos archivos en un depósito separado usando los códigos de acceso de los [*BioProjects* o *BioSamples* preexistentes](#general) y solicitando que se retire el **Run** que tiene los documentos viejos. La solicitud de retiro se puede hacer escribiendo al servicio de atención al cliente de NCBI.
<br />
<br />

>## Descargar secuencias<a name="downloading"></a>	
<br />

>### Descargar secuencias correspondientes a un código de acceso <a name="downloadingone"></a>
<br />

Como hemos visto, NCBI permite incluir amplios metadatos cuando se depositan secuencias. Sin embargo descargar **todas** las secuencias asociadas a un código de acceso puede dificultarse en este portal.  Para descargar **todas** las secuencias correspondientes a un *BioProject* específico recomendamos el uso del portal del European Bioinformatics Institute como parte del European Molecular Biology Laboratory [**(EMBL-EBI)**](https://external.ink?to=https://www.ebi.ac.uk/). Para ello siga estos pasos:
<br />
<br />

____
1. Acceda a la [**Página principal de EMBL-EBI**](https://external.ink?to=https://www.ebi.ac.uk/)
<br />

____
2. Escriba el código de acceso del *BioProject*, *BioSample*, o *SRA* de su interés y haga click en  ***Search***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/european-portal-search.png">
<br />
<br />

____
3. Desplácese hacia abajo y seleccione el link correspondiente al código de acceso que está buscando.
<br />

____
4. Aparecerá una versión resumida de los metadatos, así como todos los archivos correspondientes al código de acceso de interés. Para accesar la opción de descarga de los archivos, desplácese hacia la derecha en la sección que tiene la lista de archivos.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/dowload-ebi.png">
<br />
<br />

____
5. Haga click en ***Download All*** si quiere descargar todos los *Experiments (SRR)* asociados a este código de acceso. Si sólo quiere descargar algunos *Experiments* seleccione los archivos específicos y haga click en ***Download selected files***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/ebi-download-scroll.png">
<br />
<br />
	
>### Descargar secuencias correspondientes a varios códigos de acceso<a name="downloadingmore"></a>
<br />

Para descargar grandes cantidades de secuencias le recomendamos utilizar el [**SRA Toolkit**](https://external.ink?to=https://github.com/ncbi/sra-tools/wiki).

