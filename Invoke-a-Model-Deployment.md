## How-to invoke a Model Deployment

### Introduction

As we have seen, a Model can be easily deployed as a **REST** service. 

The service can be then invoked with an HTTPS call.

In the [Notebook](https://github.com/luigisaetta/data-science-bp/blob/main/test_housing_deployment.ipynb) there is an example that shows how to call the REST service.
The NB use Resource Principal (RP) Authorization. 

If you want to call the REST service from outside a NB session, you will need to provide a signer key.
