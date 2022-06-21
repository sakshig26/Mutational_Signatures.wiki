#** Problem Statement**

Idea is to create sequence for Mutational Signature identification that happens in Genome Sequence reference whenever there is somatic mutation takes place due to the factors deriving cancer growth.

**## Use-Case is broken down into various steps**

* Understanding and Identification of Reference Genome Data to be used.
* Collecting data files on patient level.
* Documenting Data dictionary for various data set being used.
* Deciding tools to do computational analysis.
* Preparing the modules logically.
* Merging modules by wrapper.
* Finally, optimizing code for the parallel processing.

### Data Dictionary
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/SAKSHI~1.GUJ/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/SAKSHI~1.GUJ/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;}
.xl66
	{font-weight:700;
	vertical-align:top;
	white-space:normal;}
.xl67
	{vertical-align:top;
	white-space:normal;}
.xl68
	{vertical-align:top;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Data_Clinical_Sample |  
-- | --
Fileds | Description
PATIENT_ID | Unique identifier of patient
SAMPLE_ID | Unique identifier of patient   sample
SAMPLE_COLLECTION_SOURCE | Source from where sample is   collected
SPECIMEN_PRESERVATION_TYPE | The method used for preparing   the tissue for examination and study.
SPECIMEN_TYPE | The broad cancer phenotype and   site information values for a sample to be processed.
DNA_INPUT | DNA Input
SAMPLE_COVERAGE | Sample coverage
TUMOR_PURITY | Tumor Purity
MATCHED_STATUS | Matched Status
SAMPLE_TYPE | The type of sample (i.e.,   normal, primary, met, recurrence).
PRIMARY_SITE | Text term to describe the organ   sub-division in an individual with cancer.
METASTATIC_SITE | The anatomic location to which   the cancer has spread.
SAMPLE_CLASS | The sample classification (i.e.,   tumor, cellline, xenograph).
ONCOTREE_CODE | assigning each diagnosis a unique OncoTree   code
CANCER_TYPE | Type of Cancer
CANCER_TYPE_DETAILED | CANCER_TYPE_DETAILED
SOMATIC_STATUS | Matching with some reference   somatic mutation
TMB_NONSYNONYMOUS | Tumor mutational burden (TMB)   measures the quantity of mutations found in a tumor



</body>

</html>


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/SAKSHI~1.GUJ/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/SAKSHI~1.GUJ/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-weight:700;
	text-align:center;
	vertical-align:top;
	white-space:normal;}
.xl66
	{text-align:center;
	vertical-align:top;
	white-space:normal;}
.xl67
	{font-weight:700;
	text-decoration:underline;
	text-underline-style:single;
	text-align:center;
	vertical-align:top;
	white-space:normal;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Data_Clinical_Patient |  
-- | --
Fileds | Description
SEX | Gender of Patient
VITAL_STATUS | Whether patient is alive or   deceased
SMOKING_HISTORY | Any smoking past history
OS_MONTHS | Overall survival in months since   initial diagonosis
OS_STATUS | Overall patient survival status



</body>

</html>
