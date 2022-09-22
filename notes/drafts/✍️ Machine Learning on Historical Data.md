---
aliases: [Pitfalls of Historical Data, Машинное обучение на исторических данных]
---
# [[ML|Machine Learning]] on Historical Data
## Abstract
The real world data is not like in machine learning textbooks. Financial transactions, housing prices, ad clicks, factory performance indicators, movie views and others are examples of historical data, i.e., data with an extra dimension, the time. Because of this extra dimension, historical data violates many fundamental assumptions taken for granted in classic machine learning algorithms and data engineering techniques, and thus needs to be treated differently.

In this article, we showcase the problems which arise when people blindly apply classic machine learning to historical data and to outline the steps to mitigate these problems.
## Key Ideas
- Classic cross-validation no longer works to estimate the model performance because of the data leakage. More sophisticated cross-validation procedures are required.
- For data engineering, it's no longer enough to create a static single transformation applied once. We need to have a "time machine" which can build the datasets and features for any given point in time.
- Many historical datasets have seasonality, so we have to properly choose the length of the training and test sets to reflect it
- Concept drift requires setting up proper model monitoring and frequent model retraining
- When working with multiple data sources, some of which are static and some dynamic, it takes extra care to prevent data cross-leakage
- We cannot treat data points as independent observations: data points which are closer in time are more dependent on each other. 
---
## Intro
So, you are assigned a task of building a Machine learning system on historical data, what is usually called "predictive analytics" or "predictive modeling". What are the caveats awaiting you?

First of all what is a fundamental difference about machine learning on historical data from a machine learning on any other data? 

In historical data any datapoint belongs to a certain timestamp. It goes before certain other data points and it goes after certain other data points. So, the data points are not interchangeable. They go in a certain sequence and they can't be permuted. This is dramatically different from any other machine learning setting. Most machine learning tasks assume that data points are randomly sampled from some implicit distribution, and hence, have no particular order and are independent from each other.

The difference is that you can't anymore randomly split your data into training and test data. You have to make those splits respect the timeline. 

Why is that so? Because  o
...

## Train/Test splits
In the classic ML, train/tests splits of the available data are used to estimate the model metrics. We have no access to the "real" metrics = how the model performs on the real data it never seen before, but we use a collection of randomized train/test splits to simulate this and estimate the expected model performance.

This standard technique is no longer valid when the data is historical. 

In production, at any given moment of time a deployed model has no access to the data points which arrive after this moment. So if, for the model developing and tuning, we sample train/test sets uniformly randomly from all the data available, in this simulated environment the model may actually have more information than it can have when deployed. This is not a problem if the data points are independent, but in practice, many historical datasets have dependent observations. Moreover, the magnitude of this dependence may vary based on how far away in time are the observations.

For example, housing prices at any given neighborhood within a certain month are definitely dependent. If our goal is to predict the price of some house on June 1 (a data point in test set), then using for training the price of a similar house on June 15 gives us almost complete information 

This is an example of a data leakage, and dealing with these leakages is the bigger part of proper handling of historical data. This is a form of "target leakage": a target variable or a part of it is unknowingly used to train a model, usually because of a software bug. With the historical data, in addition to avoiding direct target leakages, a ML practitioner must use extra care to prevent logical flaws leading to data leakages.


...
about nested cross-validation

## Data Engineering aspects
The goal in classic [[ML]] setting:
- transform all the available data sources into a table of `(X, y)`: features and targets. Be able to update this table when a new batch of data arrives. 
- keeping older data snapshots and model versions is recommended by [[MLOps]] textbooks but in practice, often de-prioritized in favor of faster delivery to production
- for each particular model version, it's sufficient to have it working on the current state of the data, not on all the snapshots

The goal in historical [[ML]] setting is an order of magnitude more complex:
- given all the available data, create a "time machine": a system which allows to reconstruct the features and the targets as if observed at some point in the past
	- this is often impossible to do perfectly: for example, when the data updates of at least one of the data sources are available not in real time but only at a certain granularity, say, yearly
	- so, tradeoffs and their consequences have to be carefully considered
- such a time machine is necessary to cross-validate any model version, older or newer. So, effectively, every model version must be kept compatible with every time snapshot. Which, in turns, makes it nearly impossible to just use cached data snapshots and makes it necessary to keep them dynamically reconstructed every time they are required.


## In Russian

Машинное обучение на исторических данных: топ грабель

- Разбиение выборки, историческая кросс-валидация. Утечки. 
  - Кросс-валидация требует на порядок больше compute и на порядок сложнее логически. Планируйте ресурсы: компы и умные люди
  - Проектируйте собственно систему так, чтобы она была удобным блоком для исторической кросс-валидации
- Сезональность. Сколько надо истории для корректной работы.
- Смещение фичей и таргетов с течением времени. Мониторинг смещения с помощью бейзлайнов. Борьба со смещением: тренды, fbprophet, Box-Cox и тд
- Работа с несколькими источниками данных. Перекрёстные утечки и переобучение
- Зависимость данных в близкие моменты времени. Моделирование с помощью gaussian processes. Гранулярность данных.

Чистенько считать фичи на конкретный таймстэмп

## In English



[[DataWolf]]
[[✍️ Blog Posts]]
[[Toptal]]
[[Toptal Tech Blog]]