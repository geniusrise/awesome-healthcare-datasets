# Awesome Healthcare Datasets

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome healthcare datasets for machine learning, research, and exploration.

## Contents

- [Clinical Data](#clinical-data)
  - [General EHR/ICU Data](#general-ehricu-data)
  - [Specific Conditions/Cohorts](#specific-conditionscohorts)
  - [Clinical Notes/Text](#clinical-notestext)
  - [Waveform Data](#waveform-data)
  - [Prescription Data](#prescription-data)
- [Imaging Data](#imaging-data)
  - [Radiology (X-ray, CT, MRI)](#radiology-x-ray-ct-mri)
  - [Ophthalmology](#ophthalmology)
  - [Dermatology](#dermatology)
  - [Pathology](#pathology)
  - [Microscopy](#microscopy)
  - [Dental](#dental)
  - [Other Imaging Modalities](#other-imaging-modalities)
- [Omics Data](#omics-data)
  - [Genomics](#genomics)
  - [Transcriptomics](#transcriptomics)
  - [Proteomics](#proteomics)
  - [Metabolomics](#metabolomics)
  - [Multi-omics](#multi-omics)
  - [Pharmacogenomics](#pharmacogenomics)
- [Biomedical Knowledge Graphs and Ontologies](#biomedical-knowledge-graphs-and-ontologies)
  - [General Medical Terminologies](#general-medical-terminologies)
  - [Drug and Chemical Information](#drug-and-chemical-information)
  - [Disease and Gene Information](#disease-and-gene-information)
  - [Pathway and Interaction Databases](#pathway-and-interaction-databases)
- [Public Health Data](#public-health-data)
  - [Global Health](#global-health)
  - [US-Specific Public Health](#us-specific-public-health)
  - [Health Systems and Policy](#health-systems-and-policy)
- [Biomedical Literature](#biomedical-literature)
  - [Article Databases and Collections](#article-databases-and-collections)
  - [Literature-Based Datasets](#literature-based-datasets)
- [Wearable and Sensor Data](#wearable-and-sensor-data)
- [Social Determinants of Health (SDOH)](#social-determinants-of-health-sdoh)
- [Synthetic Data](#synthetic-data)
- [Miscellaneous](#miscellaneous)
- [Contribute](#contribute)
- [License](#license)

## Clinical Data

### General EHR/ICU Data

1.  [MIMIC-III Clinical Database](https://physionet.org/content/mimiciii/1.4/) - Deidentified health data from ~40,000 critical care patients.  *Requires data use agreement and training.*
2.  [MIMIC-IV](https://physionet.org/content/mimiciv/2.2/) - Updated MIMIC-III, 2008-2019. *Requires data use agreement and training.*
3.  [eICU Collaborative Research Database](https://physionet.org/content/eicu-crd/2.0/) - Multi-center ICU data from across the US. *Requires data use agreement and training.*
4.  [AmsterdamUMCdb](https://amsterdammedicaldatascience.nl) - Deidentified health data from Amsterdam University Medical Center.
5.  [HiRID](https://physionet.org/content/hirid/1.1.1/) - High time-resolution ICU data from Bern University Hospital, Switzerland (Inselspital). *Requires Credentialed Access*.
6.   [Medical Information Mart for Intensive Care (MIMIC) - IV Emergency Department (MIMIC-IV-ED)](https://physionet.org/content/mimic-iv-ed/2.2/)
7.  [BH-CHPR, Beth Israel](https://github.com/BH-CHPR/Emergency-Department-Visit-Classification) -  Emergency department visit data with classification labels, focus on reducing ED utilization.

### Specific Conditions/Cohorts

1. [MIMIC-IV-ED](https://physionet.org/content/mimic-iv-ed/2.2/) - Emergency department data from MIMIC-IV. *Requires data use agreement and training.*
2.  [AMR-UTI](https://physionet.org/content/antimicrobial-resistance-uti/1.0.0/) - Antimicrobial Resistance in Urinary Tract Infections.
3.  [Abdominal and Direct Fetal ECG Database](https://physionet.org/content/adfecgdb/) - Multichannel fetal ECG recordings.
4.  [The Pediatric Epilepsy Research Consortium (PERC) Data](https://www.pediatriced.org/) - Data from multicenter observational studies on children with epilepsy. (Contact PERC for access)
5.  [Nationwide Emergency Department Sample (NEDS)](https://www.hcup-us.ahrq.gov/nedsoverview.jsp) - Large, publicly-available all-payer ED database (US). *Available for purchase.*
6. [National Emergency Department Samples](https://www.hcup-us.ahrq.gov/db/nation/neds/nedsdbdocumentation.jsp) - The Healthcare Cost and Utilization Project.

### Clinical Notes/Text

1.  [MIMIC-IV-Note](https://physionet.org/content/mimic-iv-note/2.2/) - Deidentified clinical notes from MIMIC-IV.  *Requires data use agreement and training.*
2.  [i2b2/n2c2 NLP Research Data Sets](https://www.i2b2.org/NLP/DataSets/) - Several datasets of deidentified clinical notes with annotations for various NLP tasks (e.g., de-identification, relation extraction). *Requires data use agreement.*
3. [mtsamples](https://www.mtsamples.com/) - A large collection of transcribed medical sample reports.
4.  [THYME corpus](https://github.com/thராஜ்/temporal_hindi) - clinical notes with temporal annotations. Contains colon cancer, brain tumor and epilepsy corpus.
5.  [Itaca clinical questions to AI (Spanish, 2026)](https://doi.org/10.5281/zenodo.24576371) - Open aggregate dataset (CC BY 4.0) from a random sample of 5,000 real clinical questions that health professionals asked an AI in Spanish: question types, MeSH topics, specialty and cited sources. Aggregates only, no patient data.

### Waveform Data

1.  [MIMIC-III Waveform Database](https://physionet.org/content/mimic3wdb/1.0/) - Waveform data matched to MIMIC-III. *Requires data use agreement and training.*
2.   [MIMIC-IV Waveform Database Matched Subset](https://physionet.org/content/mimic4wdb-matched/0.1.0/)
3.  [MIMIC-IV-ECG](https://physionet.org/content/mimic-iv-ecg/1.0/) - Diagnostic ECG data from MIMIC-IV.
4.   [PTB-XL: A large publicly available electrocardiography dataset](https://physionet.org/content/ptb-xl/1.0.3/)
5. [PhysioNet](https://physionet.org/) - Contains numerous other waveform databases (ECG, EEG, etc.) beyond MIMIC.

### Prescription Data
1.  [OpenPrescribing](https://openprescribing.net/) - Prescribing data from GPs in England.
2. [FDA Adverse Event Reporting System](https://www.fda.gov/drugs/surveillance/questions-and-answers-fdas-adverse-event-reporting-system-faers). Captures adverse drug reactions.
3. [Magistra GLP-1 Safety & Efficacy Database](https://magistra.health/en/data) - Real-world side-effect evidence for GLP-1 weight-loss drugs (semaglutide, tirzepatide), aggregated daily from PubMed, FDA FAERS, ClinicalTrials.gov, and community reports; publishes pooled clinical rates and community reporting frequencies with the sample size and distinct-source count behind every estimate. Free no-auth [JSON API](https://magistra.health/api/data?q=overview); free for research/journalism with attribution, no redistribution.
4. [US Erectile Dysfunction Medication Cash Prices (EDmedPrices.com)](https://edmedprices.com/data) - Dated US cash prices for sildenafil, tadalafil, daily tadalafil, vardenafil, avanafil, brand Viagra/Cialis, and compounded combinations across 30+ online telehealth clinics and retail cash pharmacies. Free keyless [CSV](https://edmedprices.com/data/ed-cash-prices.csv) and [JSON](https://edmedprices.com/data/ed-cash-prices.json) exports plus [Zenodo DOI](https://zenodo.org/records/24855189) under CC BY 4.0.

## Imaging Data

### Radiology (X-ray, CT, MRI)

1.  [TCIA (The Cancer Imaging Archive)](https://www.cancerimagingarchive.net/) - Excellent resource for cancer imaging.
2.  [Chest X-Ray Dataset](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) - Pneumonia detection.
3.  [RSNA Intracranial Hemorrhage Detection](https://www.kaggle.com/c/rsna-intracranial-hemorrhage-detection) - Head CT scans with hemorrhage labels.
4.  [MICCAI 2015 Challenge on Multimodal Brain Tumor Segmentation](https://academictorrents.com/details/c4f39a0a8e46e8d2174b8a8a81b9887150f44d50) - Brain tumor segmentation.
5.  [Non-Small Cell Lung Cancer CT Scan Dataset](https://academictorrents.com/details/95b58ebfc1952780cfe2102dd7290889feefad66)
6.  [PROSTATEx](https://academictorrents.com/details/5a447ff50062194bd58dd11c0fedead59e6d873c) - Prostate MRI.
7.  [MosMedData: Chest CT Scans with COVID-19 Related Findings](https://academictorrents.com/details/f2175c4676e041ea65568bb70c2bcd15c7325fd2)
8.  [LUng Nodule Analysis (LUNA16)](https://academictorrents.com/details/58b053204337ca75f7c2e699082baeb57aa08578) - Lung nodules.
9.  [NIH Chest X-ray Dataset of 14 Common Thorax Disease Categories](https://academictorrents.com/details/557481faacd824c83fbf57dcf7b6da9383b3235a)
10. [DeepLesion](https://academictorrents.com/details/de50f4d4aa3d028944647a56199c07f5fa6030ff) - CT images with lesions.
11. [Medical Segmentation Decathlon Datasets](https://academictorrents.com/details/274be65156ed14828fb7b30b82407a2417e1924a)
12. [dHCP 2nd data release -- sourcedata](https://academictorrents.com/details/515e2989eedc853a8e256424de112f6f48f10d80) - Developmental Human Connectome Project.
13. [dHCP 2nd data release -- fMRI pipeline](https://academictorrents.com/details/7197ed06604fcc7791d321afc229efe7c24dc472)
14. [PADCHEST_SJ](https://academictorrents.com/details/dec12db21d57e158f78621f06dcbe78248d14850) - Chest X-rays (Spanish labels).
15. [MURA (musculoskeletal radiographs)](https://stanfordmlgroup.github.io/competitions/mura/) - Stanford bone X-rays.
16. [National COVID-19 Chest Image Database (NCCID)](https://nhsx.github.io/covid-chest-imaging-database/) - UK COVID-19 imaging.
17. [International Neuroimaging Data-Sharing Initiative (INDI)](https://registry.opendata.aws/fcp-indi/)
18. [Open Access Series of Imaging Studies (OASIS)](https://www.oasis-brains.org/) - Brain MRI.
19. [BossDB Open Neuroimagery Datasets](https://registry.opendata.aws/bossdb/)
20. [NYU Langone & FAIR FastMRI Dataset](https://registry.opendata.aws/nyu-fastmri/) - Knee MRIs.
21. [The Human Connectome Project](https://registry.opendata.aws/hcp-openaccess/)
22. [RadGraph](https://physionet.org/content/radgraph/1.0.0/) - Radiology report entities/relations.
23. [RadNLI](https://physionet.org/content/radnli-report-inference/1.0.0/) - Radiology report inference.
24. [RadQA](https://physionet.org/content/radqa/1.0.0/) - Radiology report QA.
25. [UK Biobank Brain Imaging](https://www.ukbiobank.ac.uk/enable-your-research/about-our-data/neuroimaging-data) - *Requires application and approval.*
26. [ADNI (Alzheimer's Disease Neuroimaging Initiative)](http://adni.loni.usc.edu/) - *Requires application and approval.*
27. [The Cancer Genome Atlas (TCGA) Clinical Data Resource imaging data ](https://wiki.cancerimagingarchive.net/pages/viewpage.action?pageId=70226904). TCIA contains imaging data associated with subjects from TCGA.


### Ophthalmology

1.  [Labeled Optical Coherence Tomography](https://academictorrents.com/details/198145c88af9a1d61ba8070f5b05c3539896ff4e) - Retinal OCT.
2.  [e_ophtha](https://www.adcis.net/en/third-party/e-ophtha/) - A database of retinal images used for the detection of diabetic retinopathy.
3.  [DIARETDB0 and DIARETDB1](https://www.it.lut.fi/project/imageret/diaretdb1/) - Diabetic retinopathy databases and evaluation protocols.
4. [MESSIDOR and Base de Datos Oftalmologica de la Region de Murcia (BDOR-Murcia)](https://www.adcis.net/en/third-party/messidor/) - Datasets for computer-aided diagnosis of diabetic retinopathy.
5. [STARE (Structured Analysis of the Retina)](https://cecas.clemson.edu/~ahoover/stare/) - Retinal images with vessel segmentations and disease labels.
6.  [DRIVE: Digital Retinal Images for Vessel Extraction](https://www.isi.uu.nl/Research/Databases/DRIVE/) - Retinal images for vessel segmentation.
7.  [RFMiD](https://www.kaggle.com/datasets/andrewmvd/retinal-fundus-multi-disease-dataset) - Retinal Fundus Multi-disease Image Dataset.
8. [A-Fundus](https://data.mendeley.com/datasets/nk9r-fdrbp/1)- pediatric fundus images.

### Dermatology
1.  [ISIC Archive (International Skin Imaging Collaboration)](https://www.isic-archive.com/) - A large collection of dermoscopic images of skin lesions.
2.  [HAM10000 dataset](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DBW86T) - "Human Against Machine with 10000 training images" - dermoscopic images.
3.  [DermNet NZ](https://dermnetnz.org/image-library/) - While primarily a resource for information, DermNet NZ has a vast image library, though it is primarily for educational use and may have copyright restrictions.
4.  [PAD-UFES-20](https://data.mendeley.com/datasets/zr7vgbcyr2/1) - Skin lesion images with clinical data.

### Pathology

1.  [CAMELYON17 breast cancer](https://academictorrents.com/details/fedc1a6b331fb8d9e56001ebad8429621bbf2379) - Lymph node metastasis.
2.  [PatchCamelyon (PCam)](https://github.com/basveeling/pcam) - A benchmark dataset for machine learning, derived from Camelyon16.
3.   [Computational Precision Medicine](https://github.com/labsyspharm/cpm-pathology) - Giga-pixel pathology images from the University of Pittsburg.
4.  [The Cancer Genome Atlas (TCGA)](https://www.cancer.gov/tcga) - Includes histopathology images alongside genomic data. *Requires data use agreement and, for some data, IRB approval.*
5.  [TCGA virtual spatial transcriptomics atlas](https://huggingface.co/datasets/ratschlab/TCGA_virtual_spatial_transcriptomics_atlas) - DeepSpot-M predicted transcriptome-wide ST for 28,664 TCGA H&E slides across 32 cancers (295.3M spots; gated). Manuscript: [DeepSpot-M](https://www.medrxiv.org/content/10.64898/2026.06.19.26356060v1).
6.  [HEST Xenium virtual spatial transcriptomics](https://huggingface.co/datasets/ratschlab/HEST_Xenium_virtual_spatial_transcriptomics) - DeepSpot-M predicted single-cell transcriptome-wide ST for 59 HEST-1k Xenium samples (~13.3M cells; gated). Manuscript: [DeepSpot-M](https://www.medrxiv.org/content/10.64898/2026.06.19.26356060v1).
7.  [KPMP virtual spatial transcriptomics atlas](https://huggingface.co/datasets/ratschlab/KPMP_virtual_spatial_transcriptomics_atlas) - DeepSpot-M predicted transcriptome-wide ST for 1,534 H&E kidney biopsy slides from 476 KPMP participants (~5.46M spots; linked clinical and histopathological annotations; gated). Manuscript: [Virtual spatial transcriptomics links kidney histopathology to disease-associated molecular programs](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1).
8.  [KPMP Xenium virtual spatial transcriptomics](https://huggingface.co/datasets/ratschlab/KPMP_Xenium_virtual_spatial_transcriptomics) - DeepSpot-M predicted single-cell transcriptome-wide ST for 49 H&E sections of KPMP Xenium kidney biopsies (~1.64M cells; includes the measured Xenium panel; gated). Manuscript: [Virtual spatial transcriptomics links kidney histopathology to disease-associated molecular programs](https://www.medrxiv.org/content/10.64898/2026.11.17.26368273v1).
9. [PANDA challenge](https://www.kaggle.com/c/prostate-cancer-grade-assessment/data) - Prostate cancer grade assessment.

### Microscopy

1.  [Cell Painting Gallery](https://registry.opendata.aws/cellpainting-gallery/) - Drug discovery.
2.  [Allen Cell Imaging Collections](https://registry.opendata.aws/allen-cell-imaging-collections/) - 3D cell imaging.
3. [BBBC (Broad Bioimage Benchmark Collection)](https://bbbc.broadinstitute.org/) - A collection of freely available, high-quality, biological image datasets.

### Dental

1.  [A multimodal dental dataset facilitating machine learning research and clinic services](https://physionet.org/content/multimodal-dental-dataset/1.0.0/)

### Other Imaging Modalities

1.  [MIMIC-IV-ECHO](https://physionet.org/content/mimic-iv-echo/0.1/) - Echocardiogram data from MIMIC-IV.
2. [EchoNet-Dynamic](https://echonet.github.io/dynamic/) - Echocardiogram videos with ejection fraction measurements

## Omics Data

### Genomics

1.  [TCGA (The Cancer Genome Atlas)](https://www.cancer.gov/ccg/research/genome-sequencing/tcga) - *Requires data use agreement.*
2.  [1000 Genomes Project](https://www.internationalgenome.org/data/)
3.  [Genome Aggregation Database](https://registry.opendata.aws/broad-gnomad/)
4.  [Genome in a Bottle on AWS](https://registry.opendata.aws/giab/) - Reference genomes.
5.  [GDC (Genomic Data Commons)](https://portal.gdc.cancer.gov/) - *Requires data use agreement.*
6. [UK Biobank](https://www.ukbiobank.ac.uk/) *Requires extensive application process*.

### Transcriptomics

1.  [GTEx (Genotype-Tissue Expression)](https://gtexportal.org/home/)
2.  [Gene Expression Omnibus (GEO)](https://www.ncbi.nlm.nih.gov/geo/)
3.  [ArrayExpress](https://www.ebi.ac.uk/arrayexpress/)
4.  [Expression Atlas](https://www.ebi.ac.uk/gxa/home) - A curated resource that provides information on gene expression across species and biological conditions.

### Proteomics

1. [Clinical Proteomic Tumor Analysis Consortium 3 (CPTAC-3)](https://registry.opendata.aws/cptac-3/)
2.  [Protein Data Bank (PDB)](https://www.rcsb.org/) - Protein structures.
3.  [Human Protein Atlas](https://www.proteinatlas.org/)
4.  [UniProt](https://www.uniprot.org/) - Protein sequences and annotations.
5.  MassIVE (https://massive.ucsd.edu/) and ProteomeXchange (http://www.proteomexchange.org/) - Repositories for mass spectrometry proteomics data.

### Metabolomics

1.  [Human Metabolome Database](https://hmdb.ca/)
2.  [Metabolomics Workbench](https://www.metabolomicsworkbench.org/) - A public repository for metabolomics data and metadata.

### Multi-omics
1. [cBioPortal](https://www.cbioportal.org/) - Cancer genomics.
2.  [LinkedOmics](http://www.linkedomics.org/)- A web portal that integrated TCGA data with CPTAC proteomic data.
3. [PRECOG](https://precog.stanford.edu/) - PREdiction of Clinical Outcomes from Genomic profiles

### Pharmacogenomics

1.  [Cancer Cell Line Encyclopedia (CCLE)](https://registry.opendata.aws/ccle/)
2.  [CoMMpass from the Multiple Myeloma Research Foundation](https://registry.opendata.aws/mmrf-commpass/)
3.  [NIH NCBI Sequence Read Archive (SRA) on AWS](https://registry.opendata.aws/ncbi-sra/)
4.  [Basic Local Alignment Sequences Tool (BLAST) Databases](https://registry.opendata.aws/ncbi-blast-databases/)
5.  [Encyclopedia of DNA Elements (ENCODE)](https://registry.opendata.aws/encode-project/)
6.  [Tox21](https://tripod.nih.gov/tox21/challenge/)
7.  [CTRP (Cancer Therapeutics Response Portal)](https://portals.broadinstitute.org/ctrp.v2.1/)
8. [PharmGKB](https://www.pharmgkb.org/)
9. [GDSC (Genomics of Drug Sensitivity in Cancer)](https://www.cancerrxgene.org/) - A large-scale database of drug sensitivity in cancer cell lines.

## Biomedical Knowledge Graphs and Ontologies

### General Medical Terminologies

1.  [UMLS (Unified Medical Language System)](https://www.nlm.nih.gov/research/umls/index.html)
2.  [SNOMED CT](https://www.snomed.org/) - *Requires a license, free in some countries.*
3.  [LOINC (Logical Observation Identifiers Names and Codes)](https://loinc.org/)
4.  [MeSH (Medical Subject Headings)](https://www.ncbi.nlm.nih.gov/mesh)
5.  [ICD-10 (International Classification of Diseases, 10th Revision)](https://www.cdc.gov/nchs/icd/icd10cm.htm)
6.  [ICD-9 (International Classification of Diseases, 9th Revision)](https://www.cdc.gov/nchs/icd/icd9cm.htm)
7.  [CPT (Current Procedural Terminology)](https://www.ama-assn.org/amaone/cpt-current-procedural-terminology) - *Requires a license.*
8.  [Medical Dictionary for Regulatory Activities Terminology](https://www.meddra.org/) *Requires a license.*
9.  [International Classification of Diseases for Oncology](https://www.who.int/standards/classifications/other-classifications/international-classification-of-diseases-for-oncology)
10. [OMOPHub](https://omophub.com/) - Hosted API for the OHDSI OMOP standardized vocabularies (SNOMED CT, ICD-10, LOINC, RxNorm and 120+ more), with mappings and hierarchies. *Free tier available.*

### Drug and Chemical Information

1.  [RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/)
2.  [DrugBank](https://go.drugbank.com/)
3.  [RxMix](https://mor.nlm.nih.gov/RxMix/)
4.  [RxTerms](https://lhncbc.nlm.nih.gov/MOR/RxTerms/)
5.  [Dailymed](https://dailymed.nlm.nih.gov/dailymed/app-support-mapping-files.cfm)
6. [PubChem](https://pubchem.ncbi.nlm.nih.gov/)
7. [ChEMBL](https://www.ebi.ac.uk/chembl/)
8.  [SIDER](http://sideeffects.embl.de/) - Drug side effects.
9.  [STITCH](http://stitch.embl.de/) - Chemical-protein interactions.
10. [ZINC](https://zinc.docking.org/) - Compounds for virtual screening.
11. [State of Peptides 2026](https://peptahub.com/state-of-peptides-2026) - Reference dataset of 156 peptide and peptide-adjacent compounds with regulatory status, category, route, half-life, molecular weight, CAS number, and PubChem/DrugBank/Wikidata cross-references (CSV/JSON, CC BY 4.0).
12. [vialaudit peptide lab-result datasets](https://vialaudit.com/data) - Index of 1,828 Kovera Labs certificates (client, product, lot, purity, content as % of label) and 2,087 pooled public peptide lab results by compound, plus FDA warning letters citing retatrutide and Janoshik public GLP-1 reports (CSV, CC BY 4.0).
13. [Clinical Trial Failures](https://clinicaltrialfailures.com) - About 24,000 terminated, withdrawn and suspended trials from the public US trial registry, each labelled with why it stopped (efficacy, safety, recruitment, business, operational) next to the sponsor's own wording; updated weekly, with published validation, a labelled sample on Hugging Face and DOI 10.5281/zenodo.23558833 (CC BY-NC 4.0).
14. [Precedia](https://precedia.bio) - Free search and CC BY 4.0 dataset of nonclinical toxicology precedent from FDA and EMA reviews for 456 approved products, with verbatim quotes and page numbers (web search; bulk JSON).
15. [Open regulatory datasets](https://github.com/legion-factory/open-regulatory-datasets) - Free CSV and JSON snapshots of public drug-regulatory data: FDA Orange Book products with patents, exclusivity and calculated loss-of-exclusivity dates, FDA Paragraph IV certifications, FDA OPDP untitled letters, EDQM Certificates of Suitability (CEP) and EMA medicines with EPAR document counts. The GitHub files are small samples; complete copies are on [Hugging Face](https://huggingface.co/legion-factory). FDA data is public domain; EDQM data requires credit to EDQM / Council of Europe and a disclaimer, EMA data requires crediting EMA.
16.  [CDSCO SEC Clinical-Trial Decisions (India)](https://github.com/Blackbird2Raven/cdsco-sec-objections) - regulatory decision text: ~1,100 CDSCO Subject Expert Committee clinical-trial decisions (2025), labelled by outcome and objection type, each linked to its public source minute.

### Disease and Gene Information

1.  [Orphanet Rare Disease Ontology](https://www.orpha.net/consor/cgi-bin/index.php)
2.  [GWAS Catalog](https://www.ebi.ac.uk/gwas/)
3.  [Gene Ontology](http://geneontology.org/)
4.  [Disease Ontology](http://disease-ontology.org/)
5.  [Genetic and Rare Diseases](https://rarediseases.info.nih.gov/)
6.  [Online Mendelian Inheritance in Man](https://www.omim.org/)
7.  [DisGeNET](https://www.disgenet.org/)
8. [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/) - A public archive of reports of the relationships among human variations and phenotypes.
9. [HGNC (HUGO Gene Nomenclature Committee)](https://www.genenames.org/) - Provides approved human gene nomenclature.

### Pathway and Interaction Databases

1. [Reactome](https://reactome.org/)
2. [EXPERIMENTAL FACTOR ONTOLOGY](https://www.ebi.ac.uk/efo/).
3. [UBERON anatomy](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-1-r5).
4. [Kyoto Encyclopedia of Genes and Genomes](https://www.genome.jp/kegg/)
5.  [Open-targets](https://ftp.ebi.ac.uk/pub/databases/opentargets/platform/latest/output/etl/parquet/)
6. [STRING](https://string-db.org/) - A database of known and predicted protein-protein interactions.
7. [BioGRID](https://thebiogrid.org/) - A database of protein and genetic interactions.
8.  [IntAct](https://www.ebi.ac.uk/intact/) - A molecular interaction database.

## Public Health Data

### Global Health

1.  [Global Health Observatory (GHO)](https://www.who.int/data/gho/)
2.  [World Bank Health Data](https://data.worldbank.org/topic/health)
3.  [Global Burden of Disease (GBD)](http://www.healthdata.org/gbd)
4.  [UNICEF Data](https://data.unicef.org/)
5.  [OECD Health Statistics](https://www.oecd.org/els/health-systems/health-data.htm)
6.  [Humanitarian Data Exchange](https://data.humdata.org/)
7.   [Institute for Health Metrics and Evaluation](http://www.healthdata.org/) - provides access to many more datasets related to global health.
8.  [ENCLAI Reported Infectious-Disease Case Counts 2018–2024](https://doi.org/10.5281/zenodo.21855170) - officially reported case counts for 18 diseases in 108 countries, with confirmed and suspected counts in separate columns and the originating authority on every row; deposited at Zenodo (CC BY-NC-SA 4.0).

### US-Specific Public Health

1.  [CDC WONDER](https://wonder.cdc.gov/)
2.  [Medicare.gov Data](https://data.medicare.gov/)
3.  [HealthData.gov](https://healthdata.gov/)
4.  [Medicare Provider Utilization and Payment Data](https://www.cms.gov/Research-Statistics-Data-and-Systems/Statistics-Trends-and-Reports/Medicare-Provider-Charge-Data)
5.  [National Health and Nutrition Examination Survey (NHANES)](https://www.cdc.gov/nchs/nhanes/index.htm)
6. [SEER (Surveillance, Epidemiology, and End Results Program)](https://seer.cancer.gov/) - Cancer statistics. *Requires data use agreement.*
7. [Behavioral Risk Factor Surveillance System (BRFSS)](https://www.cdc.gov/brfss/index.html) - Health-related telephone surveys.
8. [Youth Risk Behavior Surveillance System (YRBSS)](https://www.cdc.gov/healthyyouth/data/yrbs/index.htm) - Monitors health-risk behaviors among youth.
9. [Verified Supplement Evidence Dataset](https://github.com/erinheit451/verified-supplement-evidence) - Evidence-graded dietary-supplement data: dosing, bioavailability by form, drug-nutrient interactions, NHANES deficiency prevalence, FDA FAERS adverse-event signals, and cost-per-effective-dose. Every clinical claim carries a PubMed PMID. CC BY 4.0 (DOI 10.57967/hf/9356).
10. [Fiber Database](https://github.com/acalise/fiber-database) - Dietary fiber for ~200 common foods per typical serving and per 100 g, with total fiber split into soluble and insoluble, derived from USDA FoodData Central. CSV and JSON plus a no-auth JSON API, CC BY 4.0.
11. [NHANES Lab Percentiles](https://github.com/caraulani/nhanes-lab-percentiles) - Survey-weighted percentiles for 479 blood and urine lab analytes from NHANES 2011-2023, by sex and age band, with design-based 95% confidence limits. CSV, CC BY 4.0 (DOI 10.5281/zenodo.24543296).
12. [FDA MAUDE classification benchmark](https://gridlinegpu.com/benchmarks/fda-maude) - Splits, gold labels and scorer for coding FDA MAUDE medical device adverse event reports into event type, device problem, patient problem and medical specialty. Gold labels from openFDA (public domain, CC0); narratives fetched from openFDA.
13. [New US Healthcare Provider NPIs by State](https://www.kaggle.com/datasets/buildtm/new-us-healthcare-provider-npis-by-state) - Monthly counts of newly issued National Provider Identifiers by state and entity type (January 2015 to November 2026), yearly counts by primary NUCC taxonomy, and active NPIs by state, aggregated from the CMS NPPES file dated 2026-12-13. No names, addresses or NPI numbers; cells under 11 are dropped. CSV, CC0. Single-NPI lookup: [NPIPulse](https://npipulse.com/).
14. [NIH Supplement Label Filings vs Labels on Sale](https://www.healthworldlabels.com/data/nih-label-database-vs-label) - 64 labels from the NIH Dietary Supplement Label Database compared with each brand's current label (December 2026): 22 no longer matched. Filing date and result per label, with both texts where they differ. CSV, CC BY 4.0 (DOI 10.5281/zenodo.25810162). Read with the help of AI tools.
15. [NPI cardiovascular disease providers: 11 states](https://git2thechoppa.github.io/public-data-desk-examples/datasets/npi-cardiovascular-disease-11-states/) - 1,390 individual providers returned by the CMS NPPES API for the Cardiovascular Disease taxonomy in Alaska, Wyoming, Vermont, North Dakota, South Dakota, Delaware, Montana, Hawaii, Rhode Island, the District of Columbia, and New Hampshire. CSV and JSON, with a combined file and per-state files. CC0 1.0.

### Health Systems and Policy
1.  [All of Us Research Program](https://www.researchallofus.org/)
2.  [Canadian Open Neuroscience Platform (CONP)](https://portal.conp.ca/)
3. [Pharmaceuticals and Medical Devices Agency Japan](https://www.pmda.go.jp/english/pnavi_e-05.html).
4. [European Medicines Agency](https://www.ema.europa.eu/en/homepage).
5. [Kaiser Permanente Research Bank](https://researchbank.kaiserpermanente.org/) - Data from Kaiser Permanente, a large integrated healthcare delivery system (requires application and proposal).
6. [Truven Health MarketScan Databases](https://www.ibm.com/products/marketscan-research-databases) - Commercial claims and EMR data. (Requires purchase.)
7.  [Optum Clinformatics Data Mart](https://www.optum.com/business/life-sciences/real-world-data.html) - Commercial claims and EMR data. (Requires purchase, academic subscriptions available).
8. [National Inpatient Sample (NIS)](https://www.hcup-us.ahrq.gov/nisoverview.jsp) - Largest all-payer inpatient care database in the US. (Available for purchase.)
9. [National Ambulatory Medical Care Survey (NAMCS) and National Hospital Ambulatory Medical Care Survey (NHAMCS)](https://www.cdc.gov/nchs/ahcd/index.htm)- Provides data on ambulatory care visits.
10. [California Assisted Living Waiver County Availability Tracker](https://github.com/asafichaki/california-alw-open-data) - County-level participating-facility and licensed-capacity data for California's Medi-Cal Assisted Living Waiver, with DHCS statewide enrollment and waitlist totals. CSV and JSON, CC BY 4.0.
11. [California IHSS Individual Provider County Wage Rates 2026](https://github.com/asafichaki/california-senior-care-rates-open-data) - Hourly IHSS in-home caregiver wage set by each of California's 58 counties under the Medi-Cal In-Home Supportive Services program, from CDSS. Government program wages, not private-pay prices. CSV and JSON, CC BY 4.0, reproducible fetch script.
12. [Loa U.S. Healthcare Price Transparency Dataset](https://www.loacare.com/methodology) - Searchable, source-labeled U.S. hospital prices and CMS provider records covering 207,453 provider profiles, 4,702 hospital profiles, and 116,655 current hospital price rows. Includes a downloadable [964-row aggregate procedure-city benchmark CSV](https://www.loacare.com/datasets/loa-us-healthcare-price-benchmarks.csv) and public no-auth [JSON API](https://www.loacare.com/api/v1/openapi.json); use is governed by Loa's terms and no open-data redistribution license is advertised.
13. [Quebec Emergency Room Weekly Occupancy](https://sante.handled.tools/en/hebdo) - Quebec's health ministry only publishes the current hour of ER data, so this keeps every hour since August 10 2026 and averages it by week for all 120 emergency departments (occupancy, people waiting, length of stay). CSV download, CC BY 4.0.
14. [Wayfinder Atlas](https://www.thewayfinder.health/atlas) - Legal status of psilocybin, MDMA, ketamine/esketamine and ayahuasca therapy in 60 jurisdictions (194 jurisdiction-substance rows), each with primary-source links and a last-verified date. Re-verified monthly with a public changelog. CSV and JSON, CC BY 4.0 (DOI 10.5281/zenodo.21269664).
15. [US Online Therapy Session Prices (OnlineTherapy.me)](https://doi.org/10.5281/zenodo.23772949) - Self-pay price of one session at the 22 US online therapy services that publish one, each row citing the page it was read from and the date checked; re-checked monthly. CSV, CC BY 4.0.
16. [England Care Home CQC Rating Age (CareKeep)](https://carekeep.co.uk/state-of-care-home-ratings/) - Council-level CQC inspection rating age, inherited ratings, bed counts, and 10,440 Food Standards Agency hygiene matches across all 14,876 active CQC-registered care homes in all 152 English local authorities. Reconciled against live CQC profiles with CSV and JSON downloads on [GitHub](https://github.com/amosWeiskopf/england-care-home-cqc-rating-age) and [HuggingFace](https://huggingface.co/datasets/amoswskpf/england-care-home-cqc-rating-age), OGL v3.0 / CC BY 4.0 (DOI 10.5281/zenodo.25325710).
17. [US Healthcare Job Postings and Posted Pay (CareJobs.Now)](https://doi.org/10.5281/zenodo.23395728) - Open US healthcare jobs and the hourly pay employers post, by kind of job and state, read from about 270 hospitals' and health systems' own career sites (CSV, CC BY 4.0, updated daily at [carejobs.now/research](https://carejobs.now/research)).
18. [OOPI - Open Out-of-Pocket Pricing Index](https://www.rxpricetracker.com/data) - Monthly cross-source US cash drug prices across CVS, GoodRx, Costco, Cost Plus Drugs, Amazon Pharmacy, SingleCare. 109 molecules. CC-BY-4.0. Mirrors: [HuggingFace](https://huggingface.co/datasets/pharmax-ai/oopi-pricing-index), [Zenodo DOI 10.5281/zenodo.20969232](https://zenodo.org/record/20969232), [Kaggle](https://www.kaggle.com/datasets/zackkmichael/oopi-us-cash-drug-prices).
19. [Medicare Psychotherapy Payment Rates by Locality, 2026 and 2027 (OnlineTherapy.me)](https://doi.org/10.5281/zenodo.24086522) - Medicare fees for 11 psychotherapy and assessment codes in 109 localities, from CMS payment files. Includes office and facility fees and 85% and 75% of the office fee. CSV, CC BY 4.0; browsable by state at [onlinetherapy.me](https://onlinetherapy.me/for-therapists/medicare-rates).
20. [Pelvic Floor Physiotherapy Clinics in Spain (Fisios Suelo Pélvico)](https://doi.org/10.5281/zenodo.24334962) - Open list of clinics dedicated to pelvic floor physiotherapy in Spain, each reviewed by hand from its public website, with province, municipality, coordinates and specialties (JSON/JSONL, CC BY 4.0, in Spanish; the live list is at [fisiossuelopelvico.com/datos/clinicas.json](https://fisiossuelopelvico.com/datos/clinicas.json)). Mirrors: [Hugging Face](https://huggingface.co/datasets/fisiossuelopelvico/clinicas-suelo-pelvico-espana), [GitHub](https://github.com/fisiossuelopelvico/clinicas-suelo-pelvico-espana) (updated monthly).
21. [US IVF Clinic Price Postings (IVFcost.co)](https://doi.org/10.5281/zenodo.23017008) - Every US fertility clinic location in the CDC's assisted reproductive technology clinic data (479), with whether its own website posts a self-pay IVF cycle price, the amount and what it covers, the clinic page it was read from and the date checked; about a third post one. Joins to CDC success rates by clinic ID. CSV, CC BY 4.0, live copy at [ivfcost.co/data/ivf-clinic-prices](https://ivfcost.co/data/ivf-clinic-prices).
22. [US GLP-1 Cash Price Index (GLP1Prices.co)](https://doi.org/10.5281/zenodo.24523119) - What US providers charge self-paying patients for compounded and brand-name tirzepatide and semaglutide (Zepbound, Mounjaro, Wegovy, Ozempic): one row per provider, product, plan and price, with the cost per 30 days, any fee billed beside it, the provider page each price was read on and the date. November 2026: 1,224 prices from 510 providers; a new edition monthly. CSV, CC BY 4.0.
23. [US Online Menopause Treatment Prices (MenoCost.com)](https://menocost.com/data) - What about 75 US online menopause services charge for hormone therapy (estradiol patch, gel, pill and vaginal products, progesterone, compounded hormones) and the non-hormonal hot flash prescriptions (Veozah, Lynkuet, paroxetine), one row per price, each read on the service's own page with its address and the date read, re-checked daily; with weekly CMS NADAC pharmacy costs and Medicaid and Medicare spending by state. CSV and JSON, CC BY 4.0. Mirrors: [GitHub](https://github.com/founden-bot/us-menopause-treatment-prices), [Hugging Face](https://huggingface.co/datasets/menocost/us-menopause-treatment-prices).
24. [US Prescription Peptide and NAD+ Prices (PeptideCompare.co)](https://doi.org/10.5281/zenodo.24281285) - What about 460 US online clinics charge for 25 prescribed peptides and NAD+ (BPC-157, sermorelin, GHK-Cu, tesamorelin and others), one row per price with the clinic's own words, the cost per 30 days, any fee beside it, the page it was read from and the date, plus each compound's FDA standing quoted from FDA pages. CSV, CC BY 4.0, refreshed weekly ([GitHub](https://github.com/founden-bot/us-peptide-prices)).
25. [US Online TRT Clinic Cash Prices (TRTcompare.co)](https://doi.org/10.5281/zenodo.24547738) - Verified cash-pay monthly prices, mandatory memberships, lab fees, first-year cost totals, state availability, and review summaries across 35+ US online testosterone replacement therapy (TRT) and enclomiphene clinics, each row citing the clinic page and check date. CSV and JSON, CC BY 4.0, updated continuously at [trtcompare.co/data](https://trtcompare.co/data). Mirrors: [GitHub](https://github.com/founden-bot/trt-clinic-prices), [Kaggle](https://www.kaggle.com/datasets/trtcompare/us-online-trt-clinic-prices).
26. [U.S. HSA, FSA & IRS Pub 502 Medical Expense Eligibility Dataset (2024-2026)](https://github.com/WooodHead/us-hsa-fsa-limits-pub502-2026-dataset) - Machine-readable 2024-2026 U.S. IRS HSA, HDHP, Health FSA, LPFSA, and DCFSA statutory limits (Rev. Proc. 2025-19, Rev. Proc. 2025-32, 26 U.S.C. § 129), a 108-item IRS Publication 502 / IRC § 213(d) / CARES Act medical expense eligibility catalog (65 directly eligible, 18 LMN-required, 25 ineligible), and 28 delayed-reimbursement compounding benchmarks across conforming and non-conforming states (CA, NJ). CSV and JSON with a zero-dependency Python 3 verification CLI, MIT license.
27. [HSA Eligibility List (SnapHSA)](https://github.com/snaphsa-eng/hsa-eligibility-data) - Whether 57 common US medical expenses are HSA/FSA eligible (eligible, sometimes, usually not), each with the rule, the documentation to keep and its IRS source (Pub 502, Pub 969, CARES Act). English and Spanish, JSON and CSV, CC BY 4.0.
28. [Australian NDIS & Healthcare AI Privacy Disclosure Benchmark (Dec 2026)](https://theaiconsultancy.com.au/ndis-healthcare-ai-privacy-benchmark-australia/) - Observational static-HTML audit of 58 readable privacy policies across 75 Australian health/NDIS software platforms, allied health clinics, hospitals, and health funds measuring Privacy Act 1988 APP 3, APP 8 cross-border disclosures, APP 1.7-1.9 ADM clauses, zero-model-training bans, and AU onshore hosting. JSON/CSV dataset (CC-BY-4.0) with MIT CLI & Medicare/IHI/NDIS PII redactor at [jeremy665/au-health-ndis-ai-privacy](https://github.com/jeremy665/au-health-ndis-ai-privacy).
29. [U.S. Interstate Health-Profession Licensure Compacts (Compact Index)](https://doi.org/10.5281/zenodo.25232227) - Official-source status, dates and fees for six U.S. licensure compacts (NLC nursing, PSYPACT, Counseling, Social Work, PT, IMLC) across 50 states + DC, 306 state-compact records with verbatim excerpts and source links. JSON, CC BY 4.0, checked Dec 15, 2026; checker at [compactindex.com](https://compactindex.com), Kaggle mirror available.
30. [T-Compare US Telehealth Price Index](https://github.com/Sortino-IO/tcompare-telehealth-price-index) - Verified cash-pay prices from 54 US online telehealth clinics (114 rows) across TRT, enclomiphene, sermorelin and GLP-1 programs, each row with the provider source URL and December 2026 check date, membership fees, published lab costs and a 12-month all-in estimate. CSV and JSON, CC BY 4.0 (DOI [10.5281/zenodo.25399713](https://doi.org/10.5281/zenodo.25399713)). Also a public read-only [MCP server](https://www.t-compare.com/api/mcp).
31. [2026 NYC Healthcare Prices & Hospital Negotiated Rates (PatientPrices)](https://github.com/apenugon/nyc-healthcare-prices-2026) - Open CSV and JSON benchmarks of 2026 negotiated rates across all 48 NYC acute-care hospitals and 8 major NYC insurers (12.86M+ rate rows across 138,621 providers from official federal CMS Hospital MRFs & Insurer TiC files), plus clinic-vs-hospital markups, Leapfrog grades, CMS HCAHPS ratings, and ER wait times. CSV & JSON, CC BY 4.0.
32. [FDA AI-Enabled Medical Devices with Review Times and Recalls](https://automedicalai.com/data/) - One row for each of the 1,709 devices on FDA's AI-enabled device list (December 9, 2026 version), joined by submission number to openFDA review dates and recall records. 49 columns with a field guide. CSV and Excel, CC0, no sign-up.
33. [US CE/CME Requirements by State and Profession (MedCE Hub)](https://doi.org/10.5281/zenodo.23924693) - License renewal continuing education rules for 17 US health professions in the 50 states, DC and Puerto Rico: required hours, renewal period, mandatory topics and reporting method, each rule with its official state board or regulation source and the date it was checked. CSV and JSON, CC BY 4.0. The same data is served by a free JSON API at [api.medcehub.com](https://api.medcehub.com/).
34. [UK Private Healthcare Prices by Town](https://github.com/philmcp/uk-private-healthcare-prices) - Median published prices for dental implants, composite bonding, fertility treatment, hair transplants, live-in care, CT scans and cataract surgery, for the UK and 128 towns. 539 rows, each resting on at least 3 separate businesses, with the date checked and a source page. CSV, CC BY 4.0.
35. [US & International Hair-Loss Treatment, Bloodwork & FDA Laser-Cap Cash Prices (HairLossCompare)](https://doi.org/10.5281/zenodo.24548073) - Date-stamped cash prices, 12-month renewal schedules, HSA/FSA eligibility statements, 73 direct-order ferritin/thyroid/hormone hair-loss blood tests, 47 FDA 510(k) cleared laser caps, and 109 hair-transplant clinic benchmarks read directly from provider pages (CSV/JSON, CC BY 4.0, updated weekly at [hairlosscompare.com/data](https://hairlosscompare.com/data), mirrors on [HuggingFace](https://huggingface.co/datasets/hairlosscompare/hair-loss-prices) and [GitHub](https://github.com/founden-bot/hair-loss-prices)).

## Biomedical Literature

### Article Databases and Collections

1.  [PubMed Central Open Access Subset](https://www.ncbi.nlm.nih.gov/pmc/tools/openftlist/)
2.  [CORD-19](https://allenai.org/data/cord-19) - COVID-19 papers.
3.  [LitCovid](https://www.ncbi.nlm.nih.gov/research/coronavirus/) - COVID-19 literature.
4.  [PubMed](https://pubmed.ncbi.nlm.nih.gov/)
5.  [Europe PMC](https://europepmc.org/)
6.  [Microsoft Academic Graph](https://www.microsoft.com/en-us/research/project/microsoft-academic-graph/)
7.   [Semantic Scholar Open Research Corpus](https://allenai.org/data/s2orc)

### Literature-Based Datasets
1. [BioASQ](http://bioasq.org/) - Biomedical semantic indexing and question answering challenges.
2.  [ChemProt](https://biocreative.bioinformatics.udel.edu/tasks/biocreative-vi/track-5/) - Chemical-protein interactions extracted from literature.
3.  [DDI (Drug-Drug Interaction) Extraction](https://labh-curran.ucd.ie/datasets/index.php) - Drug-drug interaction extraction from biomedical texts.
4.  [POTS Open Data](https://github.com/abrarhussain-00/pots-open-data) - Cited figures and treatment evidence grades for postural orthostatic tachycardia syndrome (POTS), each traced to its study and sample size, plus a directory of 30 patient and clinician organisations across 10 regions. CSV and JSON, CC BY 4.0.
5. [Biohacker Wiki Evidence Dataset](https://github.com/shep-analytics/biohackerwiki-evidence-dataset) - 24,048 PubMed-indexed human RCTs, systematic reviews and meta-analyses across 36 supplement, lifestyle and drug topics, each with a 1-5 study-design score. CSV and JSON, CC BY 4.0.
6.  [Who labelled AI datasets, as their papers state](https://expertdataforai.com/who-labelled-datasets/) - For 12 medical imaging datasets (chest X-ray, brain MRI, pathology and skin images), what the paper of each states about the people who made its labels: who they were, how many, how the labels were checked, and pay as the paper states it, each row with a link to the paper and the date it was read, and "Not stated" where the paper says nothing. The same table has rows for legal and finance datasets. By Expert Data for AI. CSV and JSON; CC BY 4.0 except quotations.
7.  [Open Medical Reasoning](https://github.com/neurosymbolic-ai/open-medical-reasoning) - Open CC-BY-4.0 clinical guidelines and WHO ATC drug-drug interaction KnowledgeModules (7,536 WHO ATC codes, 34,658 RDF triples, quantitative OTC decompositions, and PHPT/NHPT rules with DOI provenance).
8.  [Caffeine Half-Life & Sleep Cutoff Open Data](https://github.com/carrabre/caffeine-half-life-and-sleep-data) - Source-verified pharmacokinetic caffeine half-life decay matrix (EFSA 2015 2 h/4 h/8 h adult profiles and Knutti et al. 1982 10.5 h late-pregnancy reference), bedtime cutoff schedule across 4 ceilings, and 31-drink caffeine dataset traced to MAFF, MEXT, USDA SR28, CSPI, and manufacturer labels, with a zero-dependency Python 3 CLI and integrity validator. CSV and JSON, CC BY 4.0.

## Wearable and Sensor Data

1.  [PhysioNet](https://physionet.org/) - (See also Waveform Data) Contains numerous datasets from wearable sensors.
2.  [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/index.php) - Contains several smaller datasets related to wearable sensor data, activity recognition, etc.
3. [The BIDMC PPG and respiration dataset](https://physionet.org/content/bidmc/1.0.0/) - Photoplethysmogram (PPG), respiration, and other physiological signals.
4. [VitalDB](https://vitaldb.net/) - Vital signs data collected during surgeries
5. [mHealth Dataset](https://archive.ics.uci.edu/dataset/319/mhealth+dataset) - Body motion and vital signs data.
6.  [Opportunity Dataset](https://archive.ics.uci.edu/ml/datasets/opportunity+activity+recognition) - Daily living activity recognition data.

## Social Determinants of Health (SDOH)

1.   [American Community Survey (ACS)](https://www.census.gov/programs-surveys/acs) - Provides detailed demographic, socioeconomic, and housing data at various geographic levels.
2.   [Area Health Resources Files (AHRF)](https://data.hrsa.gov/topics/health-workforce/ahrf) - County-level data on healthcare resources, demographics, and social determinants.
3.    [County Health Rankings & Roadmaps](https://www.countyhealthrankings.org/) - Provides rankings and data on various health factors and outcomes at the county level.
4.    [USDA Food Environment Atlas](https://www.ers.usda.gov/data-products/food-environment-atlas/) - Data on food access, food prices, and local food systems.
5.   [Robert Wood Johnson Foundation (RWJF) Data Hub](https://www.rwjf.org/en/data-hub.html) - Curated datasets related to health equity and social determinants.
6.   [Lifemap](https://lifemap.org.uk) - Life expectancy and healthy life expectancy for UK local authorities from the Office for National Statistics, alongside smoking, obesity and physical activity figures and, for England, deprivation scores. Free CSV/JSON downloads.

## Synthetic Data
1. [Synpuf](https://www.cms.gov/research-statistics-data-and-systems/downloadable-public-use-files/synpufs) - Medicare synthetic data.
2.  [Synthea](https://synthetichealth.github.io/synthea/) - A synthetic patient generator that models the medical history of US patients.
3. [MedGAN](https://github.com/usc-Melady/MedGAN) - Generating Multi-label Discrete Patient Records using Generative Adversarial Networks.
4. [CorGAN](https://arxiv.org/abs/1903.02629) - Correlation-Capturing Convolutional Generative Adversarial Networks for Generating Synthetic Healthcare Time-Series Data.
5. [Lab Report Corpus](https://huggingface.co/datasets/lifefrom/lab-report-corpus) - 4,000 synthetic lab reports from six countries, each as PDF, scan and phone photo, with a computed answer key for every printed result. For testing OCR and LLM extraction of lab values. No patient data, CC BY 4.0.
6. [Code Sentinel Data](https://huggingface.co/codesentineldata) - Synthetic clinical datasets built from published disease models rather than generative models trained on patient records. 59 free samples on Hugging Face, each with a sourced passport, many with a Zenodo DOI; paired observed vs. ground-truth tables browsable in the [Ground Truth Explorer](https://huggingface.co/spaces/codesentineldata/ground-truth-explorer) Space.
7. [Synthea Synthetic Patient Data Generator API](https://apify.com/johnvc/Synthea-Medical-Record-Generator-API) - Hosted API for the open-source Synthea simulator that returns synthetic FHIR R4 patient bundles and CSV tables (conditions, medications, procedures, observations, encounters) for a chosen US state, age range and gender, seedable for reproducible cohorts.

## Miscellaneous

1.  [Human Mortality Database](https://www.mortality.org/)
2.  [Longevity World Cup](https://longevityworldcup.com/api/data/athletes) - Public biological-age leaderboard and athlete profile data with JSON endpoints.
3.  [OpenNeuro](https://openneuro.org/) - Neuroimaging data.
4. IBL Neuropixels Reproducible Ephys Data on AWS](https://registry.opendata.aws/ibl-reproducible-ephys/).
5.  [Human Cell Atlas](https://www.humancellatlas.org/)
6. [Refgenie reference genome assets](https://registry.opendata.aws/refgenie/).
7. [Open Bioinformatics Reference Data for Galaxy](https://registry.opendata.aws/open-bio-ref-data/).
8. [OpenCell on AWS](https://registry.opendata.aws/czb-opencell/).
9.  [Powerlifting Percentiles](https://github.com/AwesomeZaidi/powerlifting-percentiles) - Squat, bench, deadlift and total percentiles for 182,030 raw powerlifters (2023-2025) by sex, weight class and bodyweight, derived from OpenPowerlifting. CC0, CSV and JSON.
10. [KeepOkey Fall Alert Index](https://doi.org/10.5281/zenodo.24417882) - Published claims about US fall-alert devices and services, including alert handling, pricing and contract terms, with source quotations and capture dates.
11. [CRLN Human vs AI Clinical Research Benchmark](https://huggingface.co/datasets/CRLN/crln-human-vs-ai-clinical-research-benchmark) - Aggregate results comparing learners and frontier AI models on the same clinical trial site decisions (Good Clinical Practice, ICH E6(R3)), scored on a four-level rubric. Aggregates only, no learner-level data. CC BY 4.0, DOI 10.5281/zenodo.24174733.
12. [Cureboard](https://cureboard.org/datasets) - Free catalogue of 360+ open health datasets, each with its licence, access route and the papers that used it, plus open problems with fixed splits and a public leaderboard.
13. [Longevity Ranges](https://github.com/Biokub/longevity-ranges) - Optimal and reference ranges for 156 blood biomarkers and 18 non-blood metrics, with LOINC codes, cited sources and verbatim quotes. CC BY 4.0, JSON, CSV and FHIR.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

This list is released into the public domain. See the [license file](https://github.com/yourusername/awesome-healthcare-datasets/blob/master/LICENSE) for more details.
