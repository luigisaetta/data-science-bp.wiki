## How to use a custom conda env
A custom conda env is a Conda environment that we have "modified", for example upgrading the version of ADS library.

Normally this is the process that you should follow to create a custom conda env:
1. Install a Data Science conda env
2. Clone the env
3. Install/upgrade new libraries using conda or pip
4. Publish the custom conda env to the Object Storage
5. Take note of th eOCI URL for the env on Object Storage

### Custom environment variables
In a JOBS to use that custom published conda env you need to specify mandatory those 5 env variables:

* CONDA_ENV_TYPE: published
* CONDA_ENV_REGION: <your region>, for example eu-frankfurt-1


