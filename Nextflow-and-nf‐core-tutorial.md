
© 2025 Abdoallah Sharaf

# Nextflow
Honestly, running fastp once on each of the samples is super annoying. I guess we could generate a bash script to do it for us, but that would be not very easy and it would likely run in parallel, and we'd still have to manually take care of the directory structures for the results, and keep track of which versions of the software we used etc. etc. etc. And this was just for one bioinformatic tool! A typical pipeline may have upwards of 10 tools used in sequence, with the outputs combined in certain ways.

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

If you are not generally excited by Nextflow or programming, then the good news is that it will still be working with Nexflow by using the developed pipelines at [nf-core](https://nf-co.re/). nf-core is a community effort to collect a curated set of analysis pipelines built using Nextflow. It provides highly automated and optimized pipelines that guarantee the reproducibility of results for their users. Single users profit from portable, documented, and easy-to-use workflows.

Sure, not all analysis pipelines are available, including genome assembly, but the good news is that a couple of related pipelines are available, which can be used for our data. Then, let's take a look at it. 

> **Exercise**: You will find that there is considerable documentation on nf-core [here](https://nf-co.re/docs/usage/introduction). Also, please read carefully documentation of the nf-core [taxprofiler pipeline](https://nf-co.re/taxprofiler/1.2.2/)

i believe that after reading the pipeline documentation, you can run it by yourself but here i will brief some hands-on.

Let's start from the very beginning using nf-core. We can use a pipeline called [fetching](https://nf-co.re/fetchngs/1.12.0) to download the raw data from GeneBank. One advantage of using this pipeline is that it will prepare the metadata file for us after activating the falg ````--nf_core_pipeline taxprofiler````

[![Open in Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?repo=assemkadry/AfricaBP-Biodiversity-Workshop&ref=main)


> **Exercise** Try to download the sequencing raw reads from the previous Galaxy hands-on, which should now be available in the NCBI Sequence Read Archive (SRA) under the accessions ```SRR531818```: Pampa soil and ```SRR651839```: Anguil soil using the fetching pipeline. Feel free to download any raw reads that you may be interested in.

<details>
<summary>Hint</summary>

````
code ids.csv

SRR531818
SRR651839

code nextflow.config

process {
  resourceLimits = [
    cpus: 4,
    memory: 15.GB
    [
}


````
</details>


````bash
nextflow run nf-core/fetchngs -r 1.12.0 -c nextflow.config -profile docker --input ids.csv --nf_core_pipeline
taxprofiler --outdir reads_NU
````

- Did you notice that we can use the conda package management system by using the flag ````-profile conda````, another advantage of using Nextflow. 

- Now, let's run the nf-core [taxprofiler pipeline](https://nf-co.re/taxprofiler/1.2.2/), but before we need to download a database that important to taxnomy classy the reads. For simplicity, we will download the smallest database, the Viral collection of [Kraken2 databases](https://benlangmead.github.io/aws-indexes/k2).

````bash
wget https://genome-idx.s3.amazonaws.com/kraken/k2_viral_20241228.tar.gz
````
- Then, you need to create a ````databases.csv```` file as following.

````
tool,db_name,db_params,db_path
kraken2,db2,--quick,/workspace/gitpod/hello-nextflow/k2_viral_20241228.tar.gz
````

- Finally run the pipeline

````bash
nextflow run nf-core/taxprofiler -r 1.2.2  -profile docker --input raw_reads/samplesheet/samplesheet.csv --databases ./databases.csv --outdir Aip_taxpro --run_kraken2  --run_krona --perform_longread_qc --perform_longread_hostremoval False --save_analysis_ready_fastqs
````

- This command will produce massive intermediate files, so running on a Gitpode instance may not be possible. So I already set and tested it and placed the results ````/home/bio16840/Results/Aip_taxpro/```` on SequAna's server, i used kraken2 ```core_nt Database``` for this run.


> **Exercise**: While we wait let's try to generate the DAG graph for ````nf-core/fetchngs```` and ````nf-core/taxprofiler```` pipelines.
