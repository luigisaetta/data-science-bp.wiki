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

### Complete example
The complete example is [here](https://github.com/luigisaetta/data-science-bp/blob/main/deploy_cal_housing_new_ads.ipynb)