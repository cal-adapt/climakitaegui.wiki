# Installing climakitaegui (1.3.0) locally using conda environment

`climakitaegui` is dependent on the base `climakitae` package, so that package needs to be installed first:

1. [Install climakitae using conda](https://github.com/cal-adapt/climakitae/wiki/Installing-climakitae-(1.3.0)-locally-using-conda-environment)

2. Activate `climakitae` environment: `conda activate climakitae`

3. Download the conda lockfile from the cae-environments repo: [Linux](https://github.com/cal-adapt/cae-environments/blob/main/conda-lock/climakitae/1.3.0/conda-linux-64.lock) | [Windows](https://github.com/cal-adapt/cae-environments/blob/main/conda-lock/climakitae/1.3.0/conda-win-64.lock) | [MacOS Intel](https://github.com/cal-adapt/cae-environments/blob/main/conda-lock/climakitae/1.3.0/conda-osx-64.lock) | [MacOS Apple Silicon](https://github.com/cal-adapt/cae-environments/blob/main/conda-lock/climakitae/1.3.0/conda-osx-arm64.lock)

4. Run: `conda upgrade --file conda-linux-64.lock` (Linux) | `conda upgrade --file conda-win-64.lock` (Windows) | `conda upgrade --file conda-osx-64.lock` (MacOS Intel) | `conda upgrade --file conda-osx-arm64.lock` (MacOS Apple Silicon)

5. Run: `pip install https://github.com/cal-adapt/climakitaegui/archive/refs/tags/1.3.0.zip`