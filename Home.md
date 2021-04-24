<img alt="scasa logo" src="https://github.com/eudoraleer/scasa/blob/main/doc/SCASA_LOGO.png">

# Welcome to to scasa wiki!

__scasa__ is a single cell transcript quantification software designed for single cell RNA-Sequencing data. The software comprises pseudo-alignment to quantification steps. Here we show detailed instructions and examples on how to use __scasa__ as part of a single-cell RNA-seq workflow.

## scasa format

__scasa__ works with raw __FASTQ__ files directly or  __Salmon Alevin, Kallisto scasa__ alignment output files could be supplied to scasa for scRNA-Sequencing quantification, which can be generated efficiently from raw sequencing data using the respective tools, e.g. using [__scasa__](https://github.com/eudoraleer/scasa/tutorial).

## Usage

Type  `scasa --help` in the terminal to see a list of available commands.

~~~
> scasa
Usage: scasa [options] [arguments]

List of options:

--help,h                    0. Help Page to Display All Options
--project,-p                1. Create a Project Name
--mapper,-m                 2. Choose an Alignment Tool
--align,-a                  3. Alignment Step
--quant,-q                  4. Quantification Step
--in,-i                     5. Provide an Input Directory
--fastq,f                   6. Input FASTQ Files
--samplesheet,-s            7. Provide a Samplesheet
--out,-o                    8. Provide an Output Directory
--ref,-r                    9. Reference Transcriptome Fasta File
--index,-e                  10. To Index Reference Fasta File
--index_dir,-d              11. Index File Directory if Index was Prebuilt
--whitelist,-w              12. Provide a Whitelist for Barcode Correction
--tech,-t                   13. Sequencing Technology Used
--cellthreshold,-c          14. Number of Cells to Retain
--nthreads,-n               15. Set the Number of Threads to Use
--postalign_dir,-g          16. Post-alignment Directory if Alignment was Done in Prior
--createxmatrix,-b          17. To Generate Xmatrix
--xmatrix,-x                18. X-Matrix directory

~~~
### 0. Help Page to Display All Options
Use `--help,h` to view all options to scasa.
~~~
> scasa
example: scasa --help

(List of options)
~~~
### 1. Create a Project Name
Use `--project` to pass project name to scasa <STRING, optional, if option is not used, default is set to My_Project. No space is allowed, please use '-' or '_' or "." symbols to replace space. If you want to rerun existing folder, provide the timestamp suffix project folder name (not project directory), for example: My_Project_202104241111>.

~~~
Usage: scasa --project [arguments]
Example: scasa --project SCRNASEQ_PROJECT
~~~
### 2. Choose an Alignment Tool
Use `--mapper` to state an alignment tool to be used for alignment step. <STRING, optional, currently scasa only supports two options to --mapper: __salmon_alevin__, __kallisto_bus__. Default is set to __salmon_alevin__>.
~~~
Usage: scasa --mapper [arguments]
Example: scasa --mapper salmon_alevin

Arguments available: 
--mapper salmon_alevin
--mapper kallisto_bus