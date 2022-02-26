## Why ADSTuner?

If you want to get the most out of your Machine Learning (ML)  Model you can do many different things:
* get more data for training (always a good thing to do)
* get better data
* improve your data preparation pipeline
* do some "feature engineering"
* try with different algorithms
* ....

but there is always an activity that can seem difficult, at least for non-expert: tuning the hyper-parameters of the model.

**ADSTuner** is a tool provided by Oracle, as part of our Accelerated Data Science Library (ADS), that can greatly simplify this task.
And what is really interesting, ADS now is **Open Source** and can be installed even outside of OCI Data Science.

## Hyper-parameters.

In ML there is a wide set of available algorithms and implementations. And one of the first difficult decisions is: which one to choose that is the best for our project?

Well, unfortunately, there is no "one best". Here we must be guided by the experience.
If we constrain our discussion to problems based on "tabular data", with enough confidence we can say that we have two choices:
* Gradient Boosting Models (GBM)
* Specialized Neural Networks (like TabNet)

This is at least the experience that you get if you give from time to time, as me, a close look to **Kaggle**.

But every algorithm has parameters. At the end of the story, when we use the term "training" it actually means that using mathematical techniques, we're trying to define the best parameters for our model.

Some of the parameters "are learned" from the model during the training. Some parameters are not defined by the "Gradient Descent" (in the case of Neural Networks") or by the optimization loop and must be in some way decided.

Let us give some examples of these parameters not learned:
* In case of a Fully Connected Neural Network: the **number of layers**, the **number of neurons** for each layer
* The **learning rate**
* In the case of Ensembles of Trees: the **number of trees** (number of individual predictors), the **maximum depth** of the trees
* Parameters controlling the measures to avoid overfitting

All these parameters are called Hyper-parameters. In one sentence: _parameters are learned during the training, hyper-parameters are not learned and must be set "from outside_.

Now, in many complex cases, a careful definition of the hyper-parameters values can give a nice boost to the performance of your model. In my experience, if you have done the best for all the other tasks (good data, ...) you can even get a 10% of improvement,  maybe more (maybe less, it depends).

So in every real-world project, if you want to get the most of the performances out of your model, you need to do "hyper-parameters optimization". 

In three characters: **HPO**.

## How to do HPO?

Ok, "no free lunch here". The optimal choice of hyper-parameters is not an easy task. As I said, it requires experience. But also, a good method and tools.

First of all, you need to know which one to set.

Some of these are in some way common to different types of algorithms, like for example the **learning rate**. Some are very specific to the algorithm. So: 
1. **you need to know which one you should, in general, consider** (this is part of what we will call the strategy)
2. **you need to know which one you should consider inside your HPO strategy**. Some parameters are more important, some others could be important in your specific setting (for example, if overfitting is a real problem)
3. you should define a reasonable range to explore, for each of the hyper-parameters inside your strategy
4. Then, you should in a systematic way explore the space of all possible combinations to find the one, or the range, where you get the best performances.

Oh, I have forgotten one thing: before starting this journey, you must have carefully defined the metrics to define "the best model". In simple cases, it could be accuracy (for classification) and MAE (for regression). In some other cases, the choice is not obvious. The best thing would be to have a "single metric" as the reference for tuning.

At this point, some people could think: no, it is **too complicated**. I need the help of experts here.
Well, my opinion here is that ML and AI is a knowledge-intensive field. There is not a magic weapon, a silver bullet usable by everyone. 
Only the teams with skilled Data Scientists will be able to get the best results in complex projects.
But, nowadays, we have technology and tools that can help simplify HPO.

This is part of the efforts in "AI Democratization".

One of these tools is **ADSTuner** and I want to give an idea of how to use it and how it can simplify HPO for you.

## ADSTuner: a short introduction.

ADSTuner is a tool, developed by Oracle and based also on Open Source technology (Optuna).
One of the goals for its design has been to simplify HPO. To write fewer lines of Python code to use it.

**First**: you have already chosen the algorithm you want to use. As I said, it is a tool for HPO. We have AutoML technology that could do the choice of the algorithm for you, but this is another subject.
If you want to control the pipeline and decide which algorithm to use, the best choice is ADSTuner.
There is a wide list of supported algorithms [here](https://docs.oracle.com/en-us/iaas/tools/ads-sdk/latest/user_guide/model_training/automl.html#notebook-example-hyperparameter-optimization-with-adstuner)

Amongst the supported algorithms, you find **XGBoost, LightGBM**, together with the more basic ones.

2. you can leave the decision on which parameters to tune to ADSTuner or define the list. In other words, if you want you can define the hyper-space explored in the search for the optimal setting, or leave the choice to ADSTuner.
3. then you can define the metric used for the optimization, or again leave the choice to ADSTuner. For example, for a classification problem, the default choice is Accuracy, but you can set a different choice or even define a custom metric.
4. you define criteria for terminating the HPO session: for example, you can specify a maximum "time budget" or a maximum number of trials.
5. you launch the ADSTuner session inside a Notebook Session. And, the HPO is done asynchronously. In other words, you can leave it running and from time to time to see which are the best trials or even get a plot.

At the end you will get, inside a nice Pandas DataFrame:
* the list of the trials, with the value chosen for the hyper-parameters and the value obtained for the metric
* The index of the best trial, the one with the maximum (or minimum) value for the metric
* The value for the best parameters
* The best value for the metric

You can actually launch an HPO session with ADSTuner with a few lines of code. 

## ADSTuner: an example.

I have created a complete example [here](https://github.com/luigisaetta/data-science-bp/blob/main/ads_tuner_mlflow_xgb1.ipynb), where the chosen algorithm is XGBoost. 

For this example, the chosen dataset is the Wisconsin Breast Cancer Dataset.

## The most important steps.

First of all, we must define the Python class for the algorithm, together with the specific parameters we want to set (example: verbosity=0).
Then, inside a dictionary, we must define:
* the list of hyper-parameters that are explored (tuned) during HPO
* the range of values, constraining the exploration

These two things define **the strategy** for HPO.

```
# imports
from ads.hpo.stopping_criterion import *
from ads.hpo.distributions import *
from ads.hpo.search_cv import ADSTuner, NotResumableError

clf = XGBClassifier(random_state=0, verbosity=0)

# here we define the list of hyper-parameters we want to tune and the ranges
parms = {'max_depth': IntUniformDistribution(2, 10),
         'reg_alpha': LogUniformDistribution(low=1e-1, high=10),
         'n_estimators': IntUniformDistribution(50, 250, step=10)}
```

Then, we can create an **ADSTuner object**. 

In addition, we can specify that we want to do **K-fold cross-validation (CV)** and the number of folds. Then, we pass the object defining the strategy.
```
tuner = ADSTuner(clf, cv=5, strategy=parms)
```

At this point, we can launch the ADSTuner session. Here we define the criteria for exit (in this case, a maximum time budget of 1800 seconds).
```
tuner.tune(X_train, y_train, exit_criterion=[TimeBudget(1800)])
```

As exit criteria, we can also define a maximum number of trials:
```
exit_criterion=[NTrials(5)]
```

As you can see, **it is almost easy. Four lines of code!**.
But wait a minute, I do agree with you. Code is simple, but it is not so simple to define what to put inside the code.

For example:
* How to choose the ranges in the strategy?
* Why 5 folds and not 3 or seven?
* How can we be sure to have tuned all the needed hyper-parameters?

Well, in many cases, your experience will guide you. I'll add some details at the end of the article.

One more thing: **ADSTuner is async!!!**

ADSTuner by default is executed asynchronously inside the Notebook. It means that while it runs you can execute other code.
For example, with this code you can check the list of COMPLETED trials, and order it with the best trials on top.

```
# this way we show only completed trials

# you can execute this cell several times during the ADSTuner session ADSTuner by default is async
tuner.trials[tuner.trials['state'] == 'COMPLETE'].sort_values(by=['value'], ascending=False)
```

## Tracking best results in MLflow.

An interesting feature that can be used is to track the ADSTuner sessions in MLFlow.

With these lines of code you can register, in MLFlow, the best results obtained in the ADSTuner session:

```
# get the data from the best trial and track them in MLFLow
# using a myconfig.py file I avoid to show passwords in the NB
from myconfig import config
import os

TRACK_SERVER_URI = config["TRACK_SERVER_URI"]

# the key for succesfull auth is to set these two variables
# see documentation in https://www.mlflow.org/docs/latest/tracking.html
os.environ['MLFLOW_TRACKING_USERNAME'] = config["MLFLOW_TRACKING_USERNAME"]
os.environ['MLFLOW_TRACKING_PASSWORD'] = config['MLFLOW_TRACKING_PASSWORD']

mlflow.set_tracking_uri(TRACK_SERVER_URI)

EXP_NAME = "exp-xgb-adstuner2"

exp_id = mlflow.set_experiment(EXP_NAME)

with mlflow.start_run():
    mlflow.log_params(tuner.best_params)
    
    mlflow.log_metric("acc", round(tuner.best_score, 4))
    
    mlflow.end_run()
```

If you want some more details on a possible solution to set-up MLflow in Oracle OCI, you can find a detailed note [here](https://github.com/luigisaetta/data-science-bp/wiki/Using-MLflow-in-Oracle-Cloud-(OCI)).


