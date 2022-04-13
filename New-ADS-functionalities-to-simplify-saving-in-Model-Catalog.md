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
