# Installing `climakitaegui` (1.3.0) locally using pip environment

`climakitaegui` is dependent on the base `climakitae` package, which is installed as a requirement.

# Installation Steps

- `climakitaegui` requires python 3.12.x . If you do not have that version you must setup it up on your operating system. On Linux this would typically be by downloading the source and compiling it. Windows and OSX probably have pre-compiled installers that you can setup.

- Create a new empty python virtual environment.

- (optional) Although you can just `pip install climakitaegui==1.3.0`, if you want to have the dependent packages locked more closely to those used in the pangeo notebook environment of the JupyterHUB you can first install the packages from the `requirements.txt` file:
    - Download: [requirements.txt](https://raw.githubusercontent.com/cal-adapt/climakitaegui/refs/heads/release-1.3.0/requirements.txt)
    - `pip install -r requirements.txt`
- `pip install climakitaegui==1.3.0`