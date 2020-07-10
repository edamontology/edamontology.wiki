Use this page as a notepad for ideas that are not yet actionable.

# Snakemake
see https://github.com/edamontology/edamontology/issues/523

Snakemake is a simple workflow management system for specifying and evoking workflows in a python environment: https://bitbucket.org/snakemake/snakemake/wiki/Home.  It uses a rules-based system for combining tools, based on named tools and defined inputs and outputs. But these details are specific to a local snakemake installation.

Could a combination of bio.tools IDs plus EDAM Format annotations, help to standardise the description of tools/rules in snakemake, and make snakemake workflows more portable / shareable.

Understand that  @jvanheld has libraries of rules for many NGS tools + examples of workflows for ChIP-seq and RNA-seq analysis:
https://github.com/rioualen/gene-regulation

The tools used for the snakemake workflows are widely used tools, e.g. bowtie, bedtools, samtools, MACS2, …

Two threads for possible actions:
1) test how sample workflows can be entered as workflow entries in bio.tools
2) scope how bio.tools IDs and EDAM Format annotations could be applied to snakemake

# SourceData
see https://github.com/edamontology/edamontology/issues/521

Is there scope for EDAM integration with SourceData (platform for researchers and publishers to make their papers discoverable based on their data content - it is supported by SIB and various journals)
http://sourcedata.embo.org/

# Webulous and Rightfield
see https://github.com/edamontology/edamontology/issues/519

[Webulous ](https://github.com/EBISPOT/webulous) could be used to create EDAM extensions (or modifications?) from spreadsheets, and [RightField ](https://rightfield.org.uk/) to generate Excel spreadsheet templates embedded with EDAM, for curation purposes.