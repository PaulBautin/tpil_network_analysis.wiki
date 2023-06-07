# Miniconda
## Download latest miniconda linux installer from [website](https://docs.conda.io/en/latest/miniconda.html#linux-installers) and move to /tmp. /tmp is a good directory to download ephemeral items, like the miniconda bash script, which you won’t need after running it.

You can now verify the data integrity of the installer with cryptographic hash verification through the SHA-256 checksum: `sha256sum miniconda.sh`

You can now run the script: `bash anaconda.sh` and say yes to everything

You can now activate the installation by sourcing the ~/.bashrc file: `source ~/.bashrc`

You can now create a conda environment (to look up available python versions type: `conda search python`): `conda create --name env_scil python=3.7`

You can activate your new environment by typing: `conda activate env_scil` and deactivate by typing: `conda deactivate`

To remove conda environment deactivate and type: `conda remove --name env_scil --all`

To list all environments type: `conda info --envs`

To activate conda env in shell script use command:

`source /home/pabaua/miniconda3/etc/profile.d/conda.sh`
`conda init bash`
`conda activate env_scil`

