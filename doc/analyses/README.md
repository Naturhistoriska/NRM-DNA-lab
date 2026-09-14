# Analyses

- Last modified: 2026-09-14 11:22:58
- Sign: nylander

## Working with links instead of files

After the cleaning, we can create links to the cleaned data (instead of
copying) each time we need to re-use them for a task.  At this stage (*if* we
have made md5sum-verified backups), we can also delete the raw data.

Create (symbolic/soft) links from the folder in `$DIR` to the current working directory:

    $ mkdir -p /path/to/folder/where/links/are/to/be/created
    $ cd /path/to/folder/where/links/are/to/be/created
    $ find /path/to/folder/whith/fastq.gz/files/ -type f -name '*.fastq.gz' -exec ln -s {} . \;

## Create a data sheet from the sequence delivery

Many workflows require a data sheet for specifying input data. This script
[create_sample_sheet.pl](https://gist.github.com/nylander/287d1f47c669a350c2e7b97a3da58df5#file-create_sample_sheet-pl)
can help as a start. Steps:

0. Download the script and view options (`create_sample_sheet.pl --help`)
1. Change directory to the delivery folder (e.g., `cd P27213`)
2. Assuming there is a file `00-Reports/*_sample_info.txt`, run the script:

        $ create_sample_sheet.pl 00-Reports/*_sample_info.txt > sample_sheet.tsv

3. Go through the output (`sample_sheet.tsv`), and edit as needed.

## Short-read mapping to reference

### `map_and_call`

We are currently using (and [developing](https://github.com/axeljen)) the
workflow [`map_and_call`](https://github.com/axeljen/map_and_call) for
short-read mapping to reference. This workflow can handle both modern and
historical samples and includes both data filtering and variant calling.

The workflow can be run on common Swedish compute resources such as
[Pelle](https://supr.naiss.se/resource/pelle/),
[Dardel](https://supr.naiss.se/resource/dardel/), and
[Arrhenius](https://supr.naiss.se/resource/arrhenius-cpu/).

See more info on <https://github.com/axeljen/map_and_call> and
<https://github.com/axeljen/mapcall_tutorial>

### `nf-core/eager`

Previously, we have used, to some success, the nf-co.re/eager
(<https://github.com/nf-core/eager>, <https://nf-co.re/eager>) pipeline for
this task. It was tailored for low-quality or ancient DNA, but can be used for
fresh material (Illumina fastq) as well. The workflow includes a cleaning and
filtering step, so raw data can be used as input.

### See also

- <https://github.com/sanger-tol/readmapping>

