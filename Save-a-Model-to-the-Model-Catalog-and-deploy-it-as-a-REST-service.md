## Save a model and deploy it as REST service

### update (april 2022)
In April 2022 a new ADS version (2.5.9) has been released, with functionalities that enable to simplify the saving to the Model Catalog and deploy as REST service.

see: https://blogs.oracle.com/ai-and-datascience/post/serialization-model-classes

I have developed a new demo:
* [train the model](https://github.com/luigisaetta/data-science-bp/blob/main/deploy_cal_housing_new_ads.ipynb)
* [deploy as REST service from the NB](https://github.com/luigisaetta/data-science-bp/blob/main/deploy_cal_housing_new_ads.ipynb)

### Introduction

In this Wiki page we will explore two nice features of **OCI Data Science**:
1. We can save a trained ML model to the **Model Catalog**
2. Then, we can **deploy** the Model as a REST service, in an infrastructure that is Oracle Managed

### A complete example.

A complete example is in this [NoteBook](https://github.com/luigisaetta/data-science-bp/blob/main/california_housing_model_deployment.ipynb).

In the Notebook we train a model on the [California Housing Dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset), taken from scikit-learn.

After having serialized the model, it is saved as a pickle file and we then follow all the steps needed to: 
* prepare some files that will be bundled, in the Model Catalog, together with the model
* add some metadata (ml task, the "slug" identifying the conda env)
* add the input and output schema
* add some custom steps (logging, some check on the input values), to show how the REST service can be customized

### High-level view of the steps

These are the steps we need to take care of:
1. Save the trained model in a suitable serialization format
2. Create a directory for all the files that will be bundled together in the Model Catalog
3. "Prepare" all the files that will be bundled together
4. Specify some metadata
5. Customize the code in the file **score.py**
6. Save the bundle to the Model Catalog
7. Deploy the Model as a REST service

In the next notes we will follow the NB example for which we have provided a link.

###  1. Save the trained model

The model has been trained with the code

```
model = xgb.XGBRegressor(**tuner.best_params)

model.fit(X_train, y_train)
```

We can then save it, as a **pickle** file using:

```
MODEL_FILE_NAME = "model.pkl"

pickle.dump(model, open(MODEL_FILE_NAME, "wb"))
```

Pickle format is suitable in this case, since we have used XGBoost. In general, The library and the code used for the serialization needs to be carefully chosen taking into account the ML framework used to develop the model. 

For example, if you're using **Keras** (TF2) you should use the Keras native format.
Another option would be to use **ONNX**.

### 2. Create a directory where to save all "the bundled files"

```
PATH_ARTEFACT = f"./model-files"

if not os.path.exists(PATH_ARTEFACT):
    os.mkdir(PATH_ARTEFACT)
```

The directory (called model-files) is created inside the directory containing our Notebook

### 3. "Prepare" the bundle

```
artifact = prepare_generic_model(model=model, model_path=PATH_ARTEFACT,
                                 force_overwrite=True, 
                                 data_science_env=True,
                                 X_sample=X_test,
                                 y_sample=y_test,
                                 use_case_type=UseCaseType.REGRESSION)

# add the model file to the PATH_ARTEFACT directory
pickle.dump(model, open(PATH_ARTEFACT + "/" + MODEL_FILE_NAME, "wb"))

# to set the serialization format in metadata
artifact.reload(model_file_name=MODEL_FILE_NAME)
```

For this step we're using some functions from Oracle ADS.

In the example, we have used one of the conda environment provided by OCI Data Science. Therefore, we have specified

```
data_science_env=True
```

Then, ADS has identified the environment from the Notebook. If we had created a custom conda environment, we would have had to publish it to the Object Storage and specify his path.

We have also passed, as parameters, the X_test, y_test (as numpy array). In this way, ADS can automatically infer the schema for the input and output of the model and publish it in the Model Catalog.

We have also copied the model pickle file to the PATH_ARTEFACT directory. In addition, calling 

```
artifact.reload
```

we will publish the model serialization format as a metadata.

### 4. Specify metadata

In the call to the 

```
prepare_generic_model()
```
we can add some metadata. For example, we have specified that the use-case is a Regression one, with the parameter

```
use_case_type=UseCaseType.REGRESSION
```
It is also possible to create and specify some custom metadata.

### 5. Customize the code in **score.py**

We normally need to add some customizations to the behaviour of the REST service. Therefore, we need to add some code.
To do that, we need to modify the file **score.py** that is generated in the "model-files" directory. The best thing is to do again in a Notebook cell. A good starting point could be the code we have provided in the example.

Normally, you want to add:
* logging, in order to be able to see what has happened, if some wrong values are provided as input, when the model is in production as a REST service
* pre-processing of the input data; For example, scaling, or coding in case of categorical features
* post processing, if needed

Remember that, before calling the **predict** function, you must execute on the input the same transformations done on the training set, exactly with the same steps.
In the example, it is assumed that these transformations will be done on the data coming from the client and therefore are not needed.

**Guidelines**:
* write the needed code in the load_model function, to load the model from the serialized format. The code needed depends on the serialization format
* transform the input from the JSON sent on the wire to a numpy array; See the example
* eventually apply pre-processing in the provided function (pre_inference)
* add all the logging; Eventually you can disable some logging after all the tests
* test the code in the Notebook before saving to the Model Catalog; Again, see the example

### 6. Save all the bundle to the Model Catalog

It can be done using the following code, again based on ADS:
```
compartment_id = os.environ['NB_SESSION_COMPARTMENT_OCID']
project_id = os.environ['PROJECT_OCID']

set_auth(auth='resource_principal')

#
# Save to Model Catalog
#
catalog_entry = artifact.save(display_name='california-housing1', 
                              description='A model for regression',
                              # to avoid to commit (be careful)
                              ignore_pending_changes=True)
```

If you want to be sure that all the code has been already synchronized with the git repository, then set

```
ignore_pending_changes=False
```

If there are pending changes, you'll be warned.

### 7. Deploy the model as a REST service

This step can be done in two ways:
* using Python code, based on ADS functionalities
* using the Cloud UI, from the Model Catalog section

we will add some details in another Wiki page.
