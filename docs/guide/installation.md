# Installation

## Prerequisites

- Python >= 3.12
- pip
- conda, for the environment of a development clone

## Using pip

The package installs directly from the GitHub repository:

```sh
pip install git+https://github.com/{{ github_user }}/{{ repo_name }}.git
```

## From Source

1. Clone the repository:

   ```sh
   git clone https://github.com/{{ github_user }}/{{ repo_name }}.git
   ```

2. Create a dedicated environment and install:

   ```sh
   cd {{ repo_name }}
   conda env create -f environment.yml
   conda activate {{ package_name }}
   ```
