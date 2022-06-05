## How to use a custom conda env
A custom conda env is a Conda environment that we have "modified", for example upgrading the version of **ADS** library.

Normally this is the process that you should follow to create a custom conda env:
1. Install a Data Science conda env
2. Clone the env
3. Install/upgrade new libraries using conda or pip
4. Publish the custom conda env to the Object Storage
5. Take note of the OCI URL for the env on Object Storage

For example:

oci://custom_conda_envs@frqap2zhtzbe/conda_environments/cpu/generalml_p37_cpu_v1_adsnew/1.0/generalml_p37_cpu_v1_adsnewv1_0 

In a JOBS to use that custom published conda env you need to specify these 5 env variables:

* CONDA_ENV_TYPE: published
* CONDA_ENV_REGION: <your region>, for example eu-frankfurt-1
* CONDA_ENV_NAMESPACE: <namespace from Object Storage>
* CONDA_ENV_BUCKET: <bucket name>
* CONDA_ENV_OBJECT_NAME: <part of url from conda_environments till the end>, e.g.: conda_environments/cpu/generalml_p37_cpu_v1_adsnew/1.0/generalml_p37_cpu_v1_adsnewv1_0


