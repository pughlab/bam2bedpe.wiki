## bam2bedpe Module Setup Tutorial

### Clone Repository
Clone this github repo to local:

```{bash}
cd /path/to/some/directory
git clone https://github.com/mhanbioinfo/bam2bedpe/
```

### Install Conda Env

```{bash}
bash install_conda_env.sh
```

### Edit samplesheet_bam2bedpe.csv

- located in `example_config_samplesheet/`
- sample name and absolute path to bam

### Edit config_bam2bedpe.yml

- located in `example_config_samplesheet/`
- specify paths: 'OUT_DIR', 'SAMPLESHEET_PATH', 'CONDA_ACTIVATE'
- specify tool parameters: execute on slurm or local, keep temporary directory, number of chunks to process in parallel

### Run module

```{bash}
## if running locally
bash run_bam2bedpe.sh /path/to/config_bam2bedpe.yml

## if running on slurm
sbatch run_bam2bedpe.sh /path/to/config_bam2bedpe.yml
```