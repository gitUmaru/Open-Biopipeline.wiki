<p><img width="10%" height="auto" src="https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcRzx_k6YWBN9a6OMqSEWYEGW--WXoCmpjxGM-1dpKVRDOrSAGpo&usqp=CAU">

## Table of contents

1. [What is Open Biopipeline?](#what-is-open-biopipeline)
2. [What is Open Biopipeline for?](#what-is-open-biopipeline-for)
3. [What problem does Open Biopipeline solve?](#what-problem-does-open-biopipeline-solve)
4. [What design principles underlie Open Biopipeline?](#what-design-principles-underlie-open-biopipeline)

# Welcome to the Open Biopipeline wiki!

### What is Open Biopipeline?
Open Biopipeline is an open source bioinformatics tool for general and broad purposes, specifically the goal of this project is to develop a tool for researchers or students to use in order to investigate genes. This tool combines several popular existing bioinformatic tools, such as BLAST, KEGG, GO, and Protein Atlas, by consolidating them into one singular location. By using this tool you are able to retrieve: function gene annotation, protein function, clinical relevance, specific patient case information, and much more. The aim of this wiki page is to guide you through some of the specific functions that Open Biopipeline has to offer. 

### What is Open Biopipeline for?
Open Biopipeline is designed to do and help with the following items:
* Investigate target molecules for potential therapeutics
* Discover protein function and its expression in clinical cases
* Expand and illustrate the specific pathway of genes using KEGG analysis
* Provide a foundation for building your own custom pipeline
* Enable real-time analysis for nucleotide sequences
* Identify upstream and downstream molecules for drug targeting

### What problem does Open Biopipeline solve?
Typically analysis in complex distributed experiments take time and computation of several desired outputs take time and will require the process to be repeated at some point. By using this specific tool you circumvent the need to preform biological analysis on a case by case basis. 


For example, for an analysis that depends on 6 services where each service takes ~10 min to analyze, read and get ready, here is what you can expect:

> 1 service takes 10 min <br>
> 6 services take 60 min <br>
> Setup of Open Biopipeline takes 5 min <br>
> Open Biopipeline cuts analysis time significantly <br>

Reality is generally worse so individually accessing each tool can take longer, whereas Open Biopipeline is consistent, free and quick.

A quick overview of an example pipeline:
<p align="center">
  <img src="https://i.imgur.com/UWcFXx1.png">
</p>
<p align="center"><b>Figure 1.</b> Flow chart diagram of bioinformatic pipeline, displaying flow of input/outputs</p>

### What design principles underlie Open Biopipeline?
Open Biopipeline works by:

* Expediting biological analysis and consolidating relevant gene information to one space
* Using NCBI BLAST algorithm to pairwise match nucleotide
* Using UniProt to fetch gene metadata
* Web scraping through KEGG and Protein Atlas 
* Relevant clinical information as xml file
* Storing all important input information to one single place

***

<p align="center"> 
Learn more about <a href="#link">How To Use</a>
</p>