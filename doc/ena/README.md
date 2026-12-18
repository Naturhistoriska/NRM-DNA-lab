# ENA Data Submission

- Last modified: 2026-12-18 13:24:06
- Sign: nylander

## Description

(Note: *work in progress...*)

In addition to the fastq files that needs to be submitted, we need metadata
information (for the fastq files), but also information on the study from the
PI (see file [`Study_info_XXXXX.md`](Study_info_XXXXX.md)).
The necessary pieces of information is listed below.

- [ ] Sample sheet from PI (see [metadata](../metadata/README.md))
- [ ] Location of fastq files (most probably on nrmdna01.nrm.se)
- [ ] Release date (see notes below)
- [ ] Short descriptive study title (from PI)
- [ ] Study name (from PI)
- [ ] Detailed study abstract (from PI)

## 0. ENA Webin portal

Make sure you can login to the ENA webin portal:

<https://www.ebi.ac.uk/ena/submit/webin/login>

## 1. Register study

<https://ena-docs.readthedocs.io/en/latest/submit/study.html>

Login to the [Webin portal](https://www.ebi.ac.uk/ena/submit/webin). Under
"Studies (Projects)", click on "Register study".

Fill out (need to consult the PI for text!)

 - [ ] Release date (see notes below)
 - [ ] Short descriptive study title
 - [ ] Study name
 - [ ] Detailed study abstract.

You may edit these fields later. See
<https://ena-docs.readthedocs.io/en/latest/update/metadata/interactive.html#updating-studies-samples-experiments-runs-and-analyses-interactively>

Note on Release date: *The study and its associated data will not become public
until the study release date has expired. The default for a newly registered
study is to have a hold date two months after the submission date. The release
date can be as much as 2 years beyond the present date, and on this day the
study and its data will automatically be made public. Notification of this will
be sent in advance to all email addresses registered with your submission
account. You can change the release date at any time to make it sooner or
later, but once the data becomes public you may not make it private again.* See
also: <https://ena-docs.readthedocs.io/en/latest/faq/release.html>

Note on Accessions: *Once a study is registered, Webin will report two
accession numbers for the study. The first starts with PRJEB and is called the
BioProject accession. This is typically used in journal publications. The study
will also be assigned an alternative accession number that starts with ERP.
This accession number is called the study accession.*

## 2. Register samples

- [ ] Get sample sheet from PI! See the README for [metadata](../metadata/README.md).

Then see

- <https://ena-docs.readthedocs.io/en/latest/submit/samples.html>
- <https://ena-docs.readthedocs.io/en/latest/submit/samples/interactive.html>

## 3. Upload raw reads

Links: <https://ena-docs.readthedocs.io/en/latest/submit/reads.html>,
<https://networklessons.com/uncategorized/lftp-stuck-making-data-connection>

1. **Get an ENA-formatted file with file names and descriptions from user**

   Template file can be downloaded here:
   <https://www.ebi.ac.uk/ena/submit/webin/read-submission> (then choose
   **Download spreadsheet template for Read submission**, **Please select file
   format** (e.g. *Submit paired reads using two Fastq files*), **Please select
   fields** (`sample`, `study`, `instrument_model`, `library_name`,
   `library_source`, `library_selection`, `library_strategy`, `library_layout`,
   `forward_file_name`, `forward_file_md5`, `reverse_file_name`,
   `reverse_file_md5`), or seen in this example
   [`ENA_fastq2_template_XXXXX.tsv`](ENA_fastq2_template_XXXXX.tsv).

2. **Fill out the columns in the template**

   One example can be found here:
   [`ENA_fastq2_template_Azure.tsv`](ENA_fastq2_template_Azure.tsv)

   TEXT HERE

   Important: For the next step, we assume that the columns `forward_file_md5`
   and `reverse_file_md5` are empty, but that the rest of the columns
   (especially file names) are filled in!  We wish to calculate md5 sums and
   upload the filenames in that file to ENA, and then add those descriptions to
   the file.  After read files are uploaded, the tsv file is uploaded and all
   files are validated (given that samples were successfully registered).

3. **Gather files as symlinks into one folder**

   This step assumes that all fastq-file names are unique.

   The task is to create a file content where we gather fastq files that
   corresponds to specific sample.  Depending on the sequenceing strategy, a
   sample may have one, two (paired-end) or several pairs.  Exacly how the file
   can be created is thus dependent on the input. The instructions below are
   not complete, but may get you going.

   A good general tip is, however, to gather your sequence files in one folder
   (given that the file names are unique), and to do so as symbolic links to
   save space. Having them in the same folder also make it easy to upload them
   to ENA. Below is an example using `find`. Following is also a stub on how to
   preoceed given an `ENA_fastq2_template` file that you already filled in, at
   least partly.

   General command to write symbolic links to fastq files (file ending
   `.fastq.gz`) from a NGI Delivery folder to the current working directory:

        $ find /full/path/to/your/NGI/sequence/delifery/folder \
            -type f -name '*.fastq.gz' -exe ln -s {} \;

   Reminder: You might not want all of the gathered fastq files to be uploaded
   to ENA. So it is very important to filter (remove) those that shouldn't be
   included before the final lftp-step!

   Stub to start from an `ENA_fastq2_template` file (filled with required
   information, see above) to gather only the files you need:

   On nrmdna01.nrm.se:

        $ myfolder='/projects/BIO-projects/johanyla/tmp/submission'
        $ myfile='/path/to/ENA_fastq2_template_1699967766479.tsv'

        $ mkdir -p "$myfolder"
        $ cd "$myfolder"
        $ cp "$myfile" "$myfile".bkp

        $ grep -E -v '^FileType|sample' "$myfile" | awk '{print $12"\n"$13}' > files.txt
        # Add correct search/replace depending on the folder structure on nrmdna01.nrm.se:
        $ sed -i 's#/dnadata#/backup#' files.txt
        $ while read -r fil ; do
            ln -s "$fil"
          done < files.txt

4. **Calculate MD5 sums**

   Note: `parallel` is currently, 12 jul 2023, not installed globally on nrmdna01.nrm.se

        $ screen -S md5
        $ cd "$myfolder"
        $ find -L . -maxdepth 1  -name '*.fastq.gz' | parallel 'md5sum {} > {/.}.md5'
        $ sed -i 's#./##' *.md5
        $ cat *.md5 > MD5SUMS

5. **Create the fastq-submit file**

   TEXT HERE (to create, e.g., the `PRJEB64275.tsv` from `ENA_fastq2_template_1699967766479.tsv`)

6. **Upload fastq files to ENA server using `lftp mirror`**

   To hide the password, the recommended method is:
    - Create a file `~/.netrc`, with the following content (one line):

            machine webin2.ebi.ac.uk login YOURUSER password YOURPASSWORD

      and where you substitute `YOURUSER` and `YOURPASSORD` with the
      credentials used by NRM-DNA-lab (or as desired).
    - **Most important: Make sure this file have very restricted permissions:**

            $ chmod 600 ~/.netrc

    - Then change directory to where you have your fastq files, start a screen
      session, connect to ENA, and finally start the upload from the current
      working directory. Final reminder: make sure you only have the files that
      you do intend to upload in your directory.

            $ cd /projects/BIO-projects/johanyla/tmp/submission
            $ screen -S ena
            $ lftp -e "set ftp:ssl-allow off;" webin2.ebi.ac.uk
            lftp> mirror -v -p -c -R -P 10 -L --dry-run -f *.fastq.gz
            lftp> mirror -v -p -c -R -P 10 -L -f *.fastq.gz

7. **Upload and validate tsv file**

   In this step, the sample-specific fastq files will be linked to the samples
   that we provided in Step 2 ([Register samples](../metadata/README.md)).

   Open <https://www.ebi.ac.uk/ena/submit/webin/read-submission>,
   click on "Upload filled spreadsheet template for Read submission" and
   "Upload filled spreadsheet template for Read submission".
   Select your study register tsv file (e.g. `PRJEB64275.tsv`).

### Links

- ENA <https://www.ebi.ac.uk/ena/browser/submit>
- ENA Webin-CLI <https://ena-docs.readthedocs.io/en/latest/submit/general-guide/webin-cli.html>
- ENA taxon API <https://ena-docs.readthedocs.io/en/latest/retrieval/programmatic-access/taxon-api.html>
- Genbank <https://www.ncbi.nlm.nih.gov/genbank/submit_types/>
- INSDC <https://www.insdc.org/>

