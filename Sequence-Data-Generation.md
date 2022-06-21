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


























  |  
-- | --
Hugo_Symbol |  
Entrez_Gene_Id |  
Center |  
NCBI_Build |  
Chromosome |  
Start_Position |  
End_Position |  
Strand |  
Consequence |  
Variant_Classification |  
Variant_Type |  
Reference_Allele |  
Tumor_Seq_Allele1 |  
Tumor_Seq_Allele2 |  
dbSNP_RS |  
dbSNP_Val_Status |  
Tumor_Sample_Barcode |  
Matched_Norm_Sample_Barcode |  
Match_Norm_Seq_Allele1 |  
Match_Norm_Seq_Allele2 |  
Tumor_Validation_Allele1 |  
Tumor_Validation_Allele2 |  
Match_Norm_Validation_Allele1 |  
Match_Norm_Validation_Allele2 |  
Verification_Status |  
Validation_Status |  
Mutation_Status |  
Sequencing_Phase |  
Sequence_Source |  
Validation_Method |  
Score |  
BAM_File |  
Sequencer |  
t_ref_count |  
t_alt_count |  
n_ref_count |  
n_alt_count |  
HGVSc |  
HGVSp |  
HGVSp_Short |  
Transcript_ID |  
RefSeq |  
Protein_position |  
Codons |  
Hotspot |  
cDNA_change |  



</body>

</html>


### Flow-Chart

### Screen-shot attached

### References
https://www.cbioportal.org/study?id=msk_impact_2017