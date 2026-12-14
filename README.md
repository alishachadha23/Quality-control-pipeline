BioCanvas
A Django-based backend for foundational next-generation sequencing (NGS) data processing.

BioCanvas currently provides two command-line workflows for processing short-read sequencing data:
1. FASTQ quality control and preprocessing using fastp.
2. Reference-based sequence alignment using BWA-MEM and SAMtools.
The workflows are exposed as Django management commands and can be run independently. The repository contains the backend and pipeline code; it does not currently include a web interface or a complete genomic interpretation workflow.
Contents
- Overview
- Workflow
- Technology stack
- Repository structure
- Requirements
- Installation
- Usage
  - 1. FASTQ quality control
  - 2. Sequence mapping
- Inputs and outputs
- Implementation notes and limitations
- Troubleshooting
- Roadmap
- License
Overview
Sequencing instruments produce reads in FASTQ files. Before those reads can be used in downstream genomic analyses, they commonly undergo quality control and alignment against a reference genome.

BioCanvas implements these initial processing steps:
Module	Purpose	Main tool	Output
quality_control	Preprocess and filter reads; optionally collect a JSON summary	fastp	Cleaned FASTQ and optional JSON report
sequence_mapping	Align reads to a reference genome and prepare an indexed alignment file	BWA-MEM, SAMtools	Sorted BAM and BAI index


Important: Producing an alignment file is not the same as identifying or interpreting genetic variants. Variant calling, annotation, clinical interpretation, and patient-facing reporting are not implemented in the current codebase.
Workflow
                Input FASTQ
                     |
          +----------+----------+
          |                     |
          v                     |
   FASTQ quality control        |
        (fastp)                  |
          |                     |
          v                     |
   Cleaned FASTQ                 |
          |                     |
          +----------+----------+
                     |
          Reference genome (FASTA)
                     |
                     v
              BWA-MEM alignment
                     |
                     v
             SAMtools conversion
                and sorting
                     |
                     v
              Sorted BAM file
                     |
                     v
              SAMtools indexing
                     |
                     v
                BAM + BAI
The two management commands can also be run separately. The mapping command accepts a FASTQ path directly; it does not automatically consume the output of the quality-control command.
Technology stack
Application
- Python — pipeline orchestration.
- Django 5.2 — project framework and management-command interface.
Bioinformatics tools
- fastp — FASTQ preprocessing and quality filtering.
- BWA — reference-based read alignment using the BWA-MEM algorithm.
- SAMtools — SAM/BAM conversion, sorting, and indexing.
Python dependencies
The pinned version ranges are listed in [requirements.txt](requirements.txt). They include Django REST Framework, django-cors-headers, python-dotenv, PyMongo, Biopython, Requests, Pandas, NumPy, python-magic, and psutil. Not all listed packages are currently used directly by the two implemented pipeline modules.
Repository structure
biocanvas-main/
├── biocanvas/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── quality_control/
│   ├── fastp_analyzer.py
│   ├── models.py
│   ├── views.py
│   └── management/
│       └── commands/
│           └── quality_check_cli.py
│
├── sequence_mapping/
│   ├── seq_mapper.py
│   └── management/
│       └── commands/
│           └── run_seq_mapper_cli.py
│
├── manage.py
├── requirements.txt
├── Makefile
├── LICENSE
└── README.md
Key files
File	Responsibility
quality_control/fastp_analyzer.py	Locates and runs fastp, validates the input and output paths, and reads an optional JSON report.
quality_control/management/commands/quality_check_cli.py	Defines the quality_check_cli Django command and its command-line arguments.
sequence_mapping/seq_mapper.py	Checks for BWA and SAMtools, indexes the reference when needed, aligns reads, sorts the BAM, and creates its index.
sequence_mapping/management/commands/run_seq_mapper_cli.py	Defines the run_seq_mapper_cli Django command.
biocanvas/settings.py	Django project configuration.
biocanvas/urls.py	URL configuration; currently exposes the Django admin route only.
requirements.txt	Python package dependencies.


Requirements
Software
- Python 3.10 or later is recommended.
- pip
- fastp
- bwa
- samtools
The three bioinformatics executables are external system dependencies. Installing the Python requirements does not install them.

Check that the executables are available on your PATH:
python --version
fastp --version
bwa
samtools --version
Install fastp, BWA, and SAMtools using the package manager or environment manager appropriate for your operating system. For reproducible bioinformatics environments, using a dedicated Conda environment is one option.

Example with Conda:
conda create -n biocanvas python=3.11 -y
conda activate biocanvas
conda install -c bioconda fastp bwa samtools -y
Then install the Python dependencies as described below.
Installation
Clone the repository and enter its directory:
git clone <YOUR_REPOSITORY_URL>
cd biocanvas-main
Create and activate a virtual environment:
python -m venv .venv
On macOS/Linux:
source .venv/bin/activate
On Windows PowerShell:
.venv\Scripts\Activate.ps1
Install the Python dependencies:
python -m pip install --upgrade pip
pip install -r requirements.txt
Run Django's configuration check:
python manage.py check
Note: The Django project is currently a command-line-oriented backend. Starting runserver does not provide a user-facing sequencing interface; the URL configuration currently contains only the admin route.

Usage
Run commands from the directory containing manage.py, with the virtual environment activated and the external bioinformatics tools available on PATH.
1. FASTQ quality control
The quality_check_cli command runs fastp on an input FASTQ file and writes a cleaned FASTQ file. A JSON report can optionally be requested.
python manage.py quality_check_cli <input.fastq> \
  --output-fastq <cleaned.fastq> \
  --report-json <fastp_report.json> \
  --threads 4
Example:
python manage.py quality_check_cli data/sample.fastq \
  --output-fastq results/sample.cleaned.fastq \
  --report-json results/sample.fastp.json \
  --threads 4
Arguments:
Argument	Required	Description
fastq_file	Yes	Path to the input FASTQ file.
--output-fastq	Yes	Destination path for the cleaned FASTQ file.
--report-json	No	Destination path for the JSON report.
--threads	No	Number of threads passed to fastp. Defaults to 2.
--fastp-path	No	Executable name or path for fastp. Defaults to fastp.


To use a non-default fastp executable:
python manage.py quality_check_cli data/sample.fastq \
  --output-fastq results/sample.cleaned.fastq \
  --fastp-path /path/to/fastp
The command reports success or raises a Django CommandError if preprocessing fails. When --report-json is supplied, the underlying Python class parses the generated JSON report.
2. Sequence mapping
The run_seq_mapper_cli command aligns reads in a FASTQ file to a reference genome in FASTA format. It then converts and sorts the alignment and creates a BAM index.
python manage.py run_seq_mapper_cli \
  <input.fastq> \
  <reference.fasta> \
  <output.bam>
Example:
python manage.py run_seq_mapper_cli \
  data/sample.cleaned.fastq \
  reference/genome.fa \
  results/sample.sorted.bam
Arguments:
Argument	Required	Description
fastq_file	Yes	Input FASTQ file containing reads to align.
reference_fasta	Yes	Reference genome in FASTA format.
output_bam	Yes	Destination path for the sorted BAM file.


The mapping implementation:
1. Checks that bwa and samtools are available.
2. Runs bwa index if the expected .bwt index file is absent.
3. Runs bwa mem to align the reads.
4. Pipes the alignment through samtools view and samtools sort.
5. Runs samtools index on the sorted BAM file.
Expected outputs:
results/
├── sample.sorted.bam
└── sample.sorted.bam.bai
The BWA reference index files are also created alongside the reference FASTA when indexing is required.

Reference genome warning: The current management command creates a small synthetic reference FASTA if the supplied reference path does not exist. This is a development convenience only. It is not a valid substitute for the organism- and analysis-appropriate reference genome. Always provide and verify a real reference genome for scientific work.
Running the two stages in sequence
The commands are independent, so run quality control first and explicitly pass its output to the mapping command:
python manage.py quality_check_cli data/sample.fastq \
  --output-fastq results/sample.cleaned.fastq \
  --report-json results/sample.fastp.json

python manage.py run_seq_mapper_cli \
  results/sample.cleaned.fastq \
  reference/genome.fa \
  results/sample.sorted.bam
This example describes the intended single-read workflow implemented by the current commands. The current wrappers do not expose a paired-end FASTQ interface.
Inputs and outputs
Stage	Input	Output
Quality control	FASTQ reads	Cleaned FASTQ; optional fastp JSON report
Reference indexing	Reference FASTA	BWA index files alongside the FASTA
Sequence mapping	FASTQ reads and reference FASTA	Sorted BAM and BAI index


- FASTQ stores sequencing reads and their per-base quality scores.
- FASTA stores reference nucleotide sequences.
- BAM is a binary, compressed representation of sequence alignments.
- BAI is an index that supports efficient access to regions in a BAM file.
Make sure input files are valid, paths are accessible, and sufficient disk space is available for intermediate and output files.
Implementation notes and limitations
The following points describe the current repository, not a claim about planned or completed features.
- The quality-control wrapper currently constructs a single-input fastp command (-i and -o). Paired-end inputs are not exposed by its current interface.
- The sequence-mapping wrapper currently accepts one FASTQ input and uses BWA-MEM.
- The mapping pipeline uses a shell pipeline. For production use, error propagation across each pipeline stage should be reviewed and strengthened (for example, by enabling pipeline failure handling).
- The mapping command creates a synthetic reference if the requested reference file is missing. This behavior should be disabled or made an explicit opt-in before production or scientific use.
- The Django URL configuration currently exposes only /admin/. No application pages or REST API endpoints are defined in the supplied URL configuration.
- The quality_control models and views are currently placeholders; no persistence or user-facing workflow is implemented there.
- No variant calling, variant annotation, gene/disease association, clinical interpretation, or diagnostic functionality is implemented.
- The repository does not include sequencing datasets or a validated reference genome. Test with suitable sample data and a documented reference before relying on outputs.
- The supplied Makefile describes building a fastp executable from C++ source directories (src/ and inc/), but those directories are not present in this repository archive. Use an independently installed fastp executable unless those sources are added.
Scientific and operational caution
BioCanvas, in its current form, is a technical preprocessing and alignment implementation. Its outputs require appropriate quality review and downstream analysis. They should not be treated as clinical results or used to make medical decisions.

For research or production workflows, record the reference genome build and version, tool versions, command parameters, sample identifiers, and processing logs. Validate the pipeline with appropriate controls and known datasets.
Troubleshooting
Problem	Likely cause	What to check
fastp not found in PATH	fastp is not installed or is not discoverable	Install fastp or pass --fastp-path with its executable path.
bwa not found	BWA is not installed or is not discoverable	Install BWA and check PATH.
samtools not found	SAMtools is not installed or is not discoverable	Install SAMtools and check PATH.
Input FASTQ not found	Incorrect path or inaccessible file	Check the path, filename, permissions, and working directory.
Reference indexing fails	Invalid FASTA, inaccessible file, or BWA issue	Validate the FASTA and check BWA output.
Mapping fails	Invalid input, incompatible reference, missing dependency, or pipeline error	Check input formats, tool versions, file permissions, and stderr output.
JSON report cannot be read	fastp did not create the requested report	Check the fastp execution output and report destination.


Roadmap
Possible next steps for evolving the codebase include:
- Add automated tests using small, documented FASTQ and FASTA fixtures.
- Add paired-end FASTQ support to preprocessing and mapping.
- Improve subprocess management and error reporting for every pipeline stage.
- Remove implicit dummy-reference creation and validate reference inputs.
- Add structured logging, run metadata, and reproducible configuration.
- Persist sample and pipeline-run metadata.
- Expose validated workflows through REST API endpoints.
- Build a user interface for uploading data and tracking jobs.
- Add downstream modules such as variant calling and annotation, with independent validation and clear provenance.
These are suggested development directions; they are not currently implemented features.
License
See LICENSE for the license terms
```


