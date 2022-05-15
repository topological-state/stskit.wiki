# Installing Python

At this time, the recommended Python version is 3.9. However, stskit is compatible with 3.8-3.10.

The following instructions are based on the recommended [Miniconda distribution](https://docs.conda.io/en/latest/miniconda.html). Conda tries to ensure that the versions of installed packages are compatible. Furthermore, it allows you to create separate environments for different applications, which can help to avoid version conflicts. However, other distributions including the official [https://www.python.org/downloads/](Python binaries) using packages from [https://pypi.org/](PyPI) should work as well.

Install Conda according to their [https://conda.io/projects/conda/en/latest/user-guide/install/index.html](installation instructions).


# Installing required packages

Open a Terminal (Linux, Mac) or the Anaconda prompt (Windows).

Set up a new environment for stskit. Here, `sts` is the name of the Conda environment - you may choose a different one.

    conda create -q --yes -n sts "python>=3.8" pip matplotlib numpy pandas pyqt

Activate the new environment.

    conda activate sts

Install additional required packages from PyPI.

    pip install trio qtrio untangle networkx


