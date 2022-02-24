## Why ADSTuner?

Well, if you want to get the most out of your Machine Learning (ML)  Model you can try to do a lot of different things:
* get more data for training (always a good thing to do)
* get better data
* improve your data preparation pipeline
* do some "feature engineering"
* try with different algorithms
* ....

but there is always an activity that can seem difficult, at least for non-expert: tuning of the hyper-parameters of the model.

**ADSTuner** is a tool provided by Oracle as part of our Accelerated Data Science Library (ADS) that can greatly simplify this task.
And what is really interesting, ADS now is **Open Source**

## Hyper-parameters.

In ML there is a wide set of available algorithms and implementation. And one of the first difficult decisions is: which one to choose that is the best for our project.
Well, unfortunately, there is no "one best". Here we must be guided by the experience.
If we constrain our discussion to problems based on "tabular data", with enough confidence we can say that we have two choices:
* Gradient Boosting Models (GBM)
* Specialized Neural Networks (like TabNet)
This is at least the experience that you get if you give from time to time, as me, a close look to Kaggle.

But every algorithm has parameters. At the end of the story, when we use the term "training" it actually means that using mathematical techniques, we're trying to define the best parameters for our model.

Some of the parameters "are learned" from the model during the training. Some parameters are not defined by the "Gradient Descent" (in case of Neural Networks" or by the optimization and must be in some way decided.

Let us give some examples of these parameters not learned:
* In case of a Fully Connected Neural Network: the **number of layers**, the **number of neurons** for each layer
* The **learning rate**
* In the case of Ensembles of Trees: the **number of trees** (number of individual predictors), the **maximum depth** of the trees
* parameters controlling the measures to avoid overfitting

All these parameters are called Hyper-parameters. In one sentence: _parameters are learned during the training, hyper-parameters are not learned and must be set "from outside_.

Now, in many complex cases, the actual definition of the hyper-parameters values can give a nice boost to the performance of your model. In my experience, if you have done the best for all the other tasks (good data, ...) you can even get a 10% of an improvement. Maybe more (maybe less, it depends).

So in every real-world project, if you want to get the most of the performances out of your model, you need to do "hyper-parameters optimization". 

In three characters: **HPO**.

## How to do HPO?

Ok, "no free lunch here". The optimal choice of hyper-parameters is not an easy task. As I said, it requires experience. But also, a good method and tools.

First of all, you need to know which one to set.

Some of these are in some way common to different types of algorithms, like for example the learning rate. Some are very specific to the algorithm. So: 
* First, **you need to know which one you should in general consider** (this is part of what we will call the strategy)
* Second, **you need to know which one you should consider inside your HPO strategy**. Some parameters are more important, some others could be important in your specific setting (for example, if overfitting is a real problem)


