# Virtual environments

- Last modified: 2026-09-08 10:42:25
- Sign: JN

# Conda

"Conda" (and "mamba", a fast drop-in replacement for "conda") can be used for
creating and using virtual environments.

Here is an usage example where we install "jupyter lab" inside a virtual
environment. In order to use the software, we first need to activate the
environment. We end by deactivating the environment.

    $ conda create --name my_project jupyterlab numpy pandas
    $ conda activate my_project
    # Now you can start jupyter lab
    $ jupyter lab
    $ conda deactivate

If we wanted to remove the environment completely, we would use (for example):

    $ mamba remove -n my_project --all

## Installation of miniforge, a lightweight conda (and mamba) distribution

### 1. Uninstall older conda

<https://github.com/conda-forge/miniforge#unix-like-platforms-macos--linux>

    $ conda init --reverse --dry-run
    # Use this next command to take action on the rc files listed above
    conda init --reverse
    # Temporarily IGNORE the shell message
    #       'For changes to take effect, close and re-open your current shell.',
    # and CLOSE THE SHELL ONLY AFTER the 3rd step below is completed.
    CONDA_BASE_ENVIRONMENT=$(conda info --base)
    rm -rf ${CONDA_BASE_ENVIRONMENT}
    rm -f "${HOME}/.condarc"
    rm -fr ${HOME}/.conda

### 2. Install miniforge

<https://github.com/conda-forge/miniforge>

    $ curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
    $ bash Miniforge3-$(uname)-$(uname -m).sh
    # ... answer yes for auto activate.
    # ... log out, log in
    $ conda config --set auto_activate_base false
    # ... log out, log in
    $ mamba info
    $ rm Miniforge3-$(uname)-$(uname -m).sh

### 3. Add bioconda channel

<https://bioconda.github.io/>

Note: Not strictly necessary if one uses, for example,  `-c bioconda` for
installations.

    $ conda config --add channels bioconda
    $ conda config --add channels conda-forge

If needed (see ), we can also enforce "strict" channel priority

    $ conda config --set channel_priority strict

See also <https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-channels.html>

## Other examples

### Install Snakemake

<https://snakemake.readthedocs.io/en/stable/getting_started/installation.html#installation-via-conda-mamba>

    $ sudo apt remove snakemake
    $ sudo apt autoremove
    $ mamba create -y -c conda-forge -c bioconda -n snakemake snakemake

    $ mamba activate snakemake
    $ snakemake --help
    $ mamba deactivate

### Install HybPiper

<https://github.com/mossmatters/HybPiper/tree/master#setup>

    $ mamba create -y -n hybpiper -c chrisjackson-pellicle -c bioconda hybpiper

    $ mamba activate hybpiper
    $ hybpiper --help
    $ mamba deactivate

### Install epi2me-labs/wf-amplicon

<https://github.com/epi2me-labs/wf-amplicon>, <https://github.com/epi2me-labs/wf-amplicon#install-and-run>

In this example, we want to have a specific version of nextflow (and java) to
run wf-amplicon.

    $ mamba create -n nextflow-env
    $ mamba activate nextflow-env
    $ mamba install -y bioconda::nextflow==23.04.3
    $ which nextflow
    /home/nylander/miniforge3/envs/nextflow-env/bin/nextflow
    $ nextflow -v
    nextflow version 23.04.3.5875

    $ nextflow run epi2me-labs/wf-amplicon --help
    ...
    N E X T F L O W  ~  version 23.04.3
    ...
    wf-amplicon v1.2.2-gbee2c99
    ...

    $ wget https://ont-exd-int-s3-euwst1-epi2me-labs.s3.amazonaws.com/wf-amplicon/wf-amplicon-demo.tar.gz
    $ tar -xzvf wf-amplicon-demo.tar.gz

    $ nextflow run epi2me-labs/wf-amplicon \
          --fastq 'wf-amplicon-demo/fastq' \
          --reference 'wf-amplicon-demo/reference.fa' \
          -profile standard

Note: other profiles than `standard` is not tested (2026-09-08)

---

