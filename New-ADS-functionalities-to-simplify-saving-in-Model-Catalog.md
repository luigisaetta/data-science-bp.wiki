### Introduction
In release 2.5.9 of Oracle ADS a set of new classes have been released:
* AutoMLModel
* SKlearnModel
* XGBoostModel
* LightGBMModel
* PyTorchModel
* TensorFlowModel

with these classes, it is easier to serialize a trained model and save it to the Model Catalog.

### Example with XGBoost
For example, if you have trained a XGBoost regressor, you can wrap it in a XGBoostModel

```
MODEL_FILE_NAME = 'housing.json'
model = xgb.Booster()
model.load_model(MODEL_FILE_NAME)

set_auth(auth='resource_principal')

xgb_model = XGBoostModel(estimator=model, artifact_dir= PATH_ARTEFACT)
```

Then you can ***prepare*** all the artefacts:
```
# 1. prepare
xgb_model.prepare(
    inference_conda_env="generalml_p37_cpu_v1",
    training_conda_env="generalml_p37_cpu_v1",
    use_case_type=UseCaseType.REGRESSION,
    X_sample=X_test,
    y_sample=y_test,
    force_overwrite=True
)
```

You can check that all the modification made to score.py are correctly working before deploying the REST service
```
# 2. verify
print(xgb_model.verify(X_test[:10]))
```

You can save the model to the catalog:
```
# 4. after all needed changes to score.py you can save to model catalog
model_id = xgb_model.save(display_name = "cal_housing_new2", description = "new way of model deployment")
```

And, finally, deploy it as a REST service:
```
set_auth(auth='resource_principal')

# needs to specify shape, log ids... (easier from the UI)
xgb_model_deployment = xgb_model.deploy(display_name = "cal_xgb_deploy1",
                                        deployment_instance_count=1,
                                        deployment_instance_shape='VM.Standard2.2',
                                        deployment_bandwidth_mbps=10,
                                        # to attach logging to the REST service. OCID can be taken from UI
                                        deployment_log_group_id="ocid1.loggroup.oc1.eu-frankfurt-1.amaaaaaangencdya63i3qhao4bjx754lb3m2jpekev5oc55p5ebjvykbtgya"
                                       )
```

### Complete example
The complete example is [here](https://github.com/luigisaetta/data-science-bp/blob/main/deploy_cal_housing_new_ads.ipynb)