
© 2025 Abdoallah Sharaf

# Nextflow
Honestly, running fastp once on each of the samples is super annoying. I guess we could generate a bash script to do it for us, but that would not be very easy and it would likely run in parallel, and we'd still have to manually take care of the directory structures for the results, and keep track of which versions of the software we used etc. etc. etc. And this was just for one bioinformatic tool! A typical pipeline may have upwards of 10 tools used in sequence, with the outputs combined in certain ways.

What if I told you there was a better way?!

There is! It's called [Nextflow](https://www.nextflow.io/docs/latest/getstarted.html).

### Hello Nextflow

- As i'm a Nextflow ambassador, I'm going to use the official training hands-on [Hello Nextflow](https://training.nextflow.io/hello_nextflow/)

- Because of the time limitation I will go through Parts 1, 5, and 6 of the hands-on.

- Also, double-check the other nextflow sub-commands such as ````clean````, ````list```` and options such as ````-bg```` 

<details>
<summary>Hint Hello Containers</summary>

````
#!/usr/bin/env nextflow

params.character = 'turkey'

// Generate ASCII art with cowpy
process cowpy {
    container 'community.wave.seqera.io/library/cowpy:1.1.5--3db457ae1977a273'
    publishDir 'results', mode: 'copy
    input:
        val character
    output:
        path "cowpy.txt"
    script:
    """
    cowpy "Hello Containers" -c $character > cowpy.txt
    """
}
workflow {
    cowpy(params.character)
}
````
</details>

# nf-core

If you are not generally excited by Nextflow or programming, then the good news is that it will still be working with Nexflow by using the developed pipelines at [nf-core](https://nf-co.re/). nf-core is a community effort to collect a curated set of analysis pipelines built using Nextflow. It provides highly automated and optimized pipelines that guarantee the reproducibility of results for its users. Single users profit from portable, documented, and easy-to-use workflows.

Sure, not all analysis pipelines are available, but the good news is that a couple of related pipelines are available, which can be used for our data. Then, let's take a look at it. 

> **Exercise**: You will find that there is considerable documentation on nf-core [here](https://nf-co.re/docs/usage/introduction). Also, please read carefully the documentation of the nf-core [ampliseq pipeline](https://nf-co.re/ampliseq/2.14.0/)

I believe that after reading the pipeline documentation, you can run it by yourself, but here I will provide some hands-on.

Let's start from the very beginning using nf-core. We can use a pipeline called [fetching](https://nf-co.re/fetchngs/1.12.0) to download the raw data from GeneBank. One advantage of using this pipeline is that it will prepare the metadata file for us after activating the falg ````--nf_core_pipeline taxprofiler````

I'm going to use the codespace from the official training hands-on [Hello nf-core](https://training.nextflow.io/latest/hello_nf-core/)

> **Exercise** Try to download the sequencing of some raw reads from a study about [sponge microbiome](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1333385), which should now be available in the NCBI Sequence Read Archive (SRA) under the accessions ```SRX30644328```, ```SRX30644329```, and ```SRX30644330``` using the fetching pipeline. Feel free to download any raw reads that you may be interested in.

<details>
<summary>Hint</summary>

````
code ids.csv

SRX30644328
SRX30644329
SRX30644330

code nextflow.config

process {
  resourceLimits = [
    cpus: 4,
    memory: 15.GB
    ]
}


````
</details>


````bash
nextflow run nf-core/fetchngs -r 1.12.0 -c nextflow.config -profile docker --input ids.csv --nf_core_pipeline taxprofiler --outdir reads_NU
````

- Notice that we can use the conda package management system by using the flag ````-profile conda````, another advantage of using Nextflow. 

- Now, let's run the nf-core [ampliseq pipeline](https://nf-co.re/ampliseq/2.14.0/), but before we need to prepare the sample sheet first ```samplesheet.tsv``` as follows:

````bash
code samplesheet.tsv

sampleID	forwardReads	reverseReads	run
SRX30644328	reads_NU/fastq/SRX30644328_SRR35570981_1.fastq.gz	reads_NU/fastq/SRX30644328_SRR35570981_2.fastq.gz	1
SRX30644329	reads_NU/fastq/SRX30644329_SRR35570980_1.fastq.gz	reads_NU/fastq/SRX30644329_SRR35570980_2.fastq.gz	2
SRX30644330	reads_NU/fastq/SRX30644330_SRR35570979_1.fastq.gz	reads_NU/fastq/SRX30644330_SRR35570979_2.fastq.gz	3

````


````bash
nextflow run nf-core/ampliseq -r 2.14.0  -profile docker -c nextflow.config --FW_primer "GTGCCAGCMGCCGCGGTAA" --RV_primer "GGACTACHVGGGTWTCTAAT" --input samplesheet.tsv --outdir NU_16S --filter_ssu arc,mito,euk --kraken2_ref_taxonomy silva=138 --skip_cutadapt --skip_dada_taxonomy
````

- While it's running, let's discuss the used arguments (options).


> **Exercise**: While we wait let's try to generate the DAG graph for ```nf-core/fetchngs``` and ```nf-core/ampliseq``` pipelines.

> **Exercise**: Download and explore the results directory ``` NU_16S```.


<details>
<summary>Hint</summary>

````
zip -r NU_16S.zip NU_16S/
````
</details>

