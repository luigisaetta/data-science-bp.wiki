## Using MLflow in OCI

### Introduction
To get the most out of your Machine Learning model, you need to do **Hyper-parameters optimization**.

It basically means that you have to try with different combinations of the hyper-parameters, to identify which combination is the fittest to your context. 

Very often you would use a tool like Optuna, or an AutoML technology.

But, especially in a long ML project, you will do a lot of experiments, and to avoid losing some tracks, it is recommended to keep track, in a structured way, of all the trials and their results.

[MLflow](https://mlflow.org/) is a tool that can be used for tracking these experiments. In this note I'll describe a possible setup in Oracle OCI, I'll give the details for the setup and how to integrate it with Notebooks.

### Architecture
![architecture](https://github.com/luigisaetta/data-science-bp/blob/main/imgs/arch-mlflow-jpg.jpg)

### OCI Building blocks
* A **Network Load Balancer** (optional)
* A **Linux Compute VM** (In my setup, I have used as OS **Ubuntu 20.04**; 1-2 OCPU should be OK)
* A **MySQL Database Service** (standalone, 1-2 OCPU should be OK)

MySQL DB Service must not be exposed in a public subnet, since it is only accessible from the MLflow VM.
The MLflow VM is in the public subnet to make it accessible using SSH, for initial set-up and configuration.

### Software building blocks
This is the diagram of the software stack inside the Compute VM
![software architecture](https://github.com/luigisaetta/data-science-bp/blob/main/imgs/soft-arch.jpg)

**MLflow** is serving the UI and the REST API used by MLflow Python API.
**NGINX** acts as Reverse Proxy: all HTTP accessess come through it; It also adds the Basic Authentication to the flow.

### MySQL DB schema
I have created, in the MySQL DB, an administrator whose username is **mlflow** and a database 
```
mlflow_tracking_database
```

This is the list of tables:
```
+------------------------------------+
| Tables_in_mlflow_tracking_database |
+------------------------------------+
| alembic_version                    |
| experiment_tags                    |
| experiments                        |
| latest_metrics                     |
| metrics                            |
| model_version_tags                 |
| model_versions                     |
| params                             |
| registered_model_tags              |
| registered_models                  |
| runs                               |
| tags                               |
+------------------------------------+
```
The schema is created by the MLflow tracking server the first time it connects to MySQL DB. For that, you need simply to start the tracking server.

### MLflow Security
To protect and make **MLFlow** secure we use **NGINX**. NGINX is used as a **Reverse Proxy** and enables **Basic Authentication**.

**Username and passwords** to allow access to MLFlow Web UI are stored in the file: 
```
/etc/nginx/.htpasswd
```
To create the file and add a first user, the command is:

```
sudo htpasswd -c /etc/nginx/.htpasswd <username>
```

To add any additional user the command to use is:
```
sudo htpasswd /etc/nginx/.htpasswd <new user>
```
This is the **list of security measures taken to protect MLflow**:
* MySQL DB is not accessible from the Internet; It has no public IP; MLflow accesses it using a private IP.
* MLflow endpoint is not exposed to the Internet; The public subnet has security rules enabling public access only to NGINX port (80)
* As an additional security measure, you can setup a Network Load Balancer and enable access only from it
* Passwords for users are stored in a file in a hashed format
* As an additional measure, you can set up access to MLflow UI using TLS; The termination endpoint can be set up on the Load Balancer

### Access from a Notebook to MLflow
The access to MLflow is mediated by NGINX and protected with Basic Authentication. Therefore, when we want to access MLflow from the Notebook (to send parameters and metrics of the run) we need to specify a valid couple of: (username, password).

For that, we're using environment variables. Before calling MLFLow API we need to set two environment variables
```
os.environ['MLFLOW_TRACKING_USERNAME'] = config["MLFLOW_TRACKING_USERNAME"]
os.environ['MLFLOW_TRACKING_PASSWORD'] = config['MLFLOW_TRACKING_PASSWORD']
```
Note: In the example, since I don't want to show the password in the NB, the username and password are stored in a myconfig.py file and we're getting the values from that file.

In the Notebook, MLflow API calls will use the public endpoint, in the picture exposed by the Network Load Balancer.

### A complete example
You can find here a [full example Notebook](https://github.com/luigisaetta/data-science-bp/blob/main/mlflow_optuna.ipynb)

and this is the kind of result that you get in MLflow UI:
![mlflow screenshot](https://github.com/luigisaetta/data-science-bp/blob/main/imgs/mlflow1-jpg.jpg)

To interact with MLflow from inside the Notebook, you need to do the following steps:
```
# import the Python library
import mlflow

# set some variables
TRACK_SERVER_URI = config["TRACK_SERVER_URI"]

# the key for succesfull auth is to set these two variables
# see documentation in https://www.mlflow.org/docs/latest/tracking.html
os.environ['MLFLOW_TRACKING_USERNAME'] = config["MLFLOW_TRACKING_USERNAME"]
os.environ['MLFLOW_TRACKING_PASSWORD'] = config['MLFLOW_TRACKING_PASSWORD']

# initialize and set experiment ID
EXP_NAME = "exp31"
mlflow.set_tracking_uri(TRACK_SERVER_URI)
exp_id = mlflow.set_experiment(EXP_NAME)

# start the experiment
with mlflow.start_run():
    # log the hyper-parameters you're tracking
    mlflow.log_params(params)
    
    # log the metrics
    mlflow.log_metric("acc", ACC)
    
    # end the run
    mlflow.end_run()


```

### Some details on the setup

This is the command used to start MLflow on the Compute VM:
```
mlflow server --backend-store-uri   mysql+pymysql://mlflow:<pwd>@private-ip-of-db/mlflow_tracking_database --default-artifact-root file:/home/ubuntu/mlruns -h 0.0.0.0 -p 5000
```

This could be the content of a shell script to start MLflow:
```
source /home/ubuntu/anaconda3/etc/profile.d/conda.sh
conda activate mlflow
mlflow server --backend-store-uri   mysql+pymysql://mlflow:mlflow-pwd@10.0.0.64/mlflow_tracking_database --default-artifact-root file:/home/ubuntu/mlruns -h 0.0.0.0 -p 5000
```
It is important to **open port 3306** on the subnet where the MySQL DB service is exposed.
 
The configuration file for NGINX is:
```
/etc/nginx/sites-enabled/default
```

In this file, you must put this location section:
```
location / {
          proxy_pass http://localhost:5000;
          auth_basic "Restricted Content";
          auth_basic_user_file /etc/nginx/.htpasswd;
        }
```
The file myconfig.py used by Notebooks to store TRACKING_USERNAME, TRACKING_PASSWORD and TRACKING_URI has this format
```
# config for auth on MLflow
config = {
   "TRACK_SERVER_URI" : "http://public-ip:80",
   "MLFLOW_TRACKING_USERNAME" : "test1",
   "MLFLOW_TRACKING_PASSWORD" : "test1-pwd"
}
```