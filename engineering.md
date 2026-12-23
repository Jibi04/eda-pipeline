# YOU DON'T HAVE TO IMPLEMENT EVERYTHING YOU ENCOUNTER -- EXPAND YOUR UNDERSTANDING OF THE PROBLEM YOU'RE TRYING TO SOLVE.

## What am I working on?
An EDA pipeline that automates, data cleaning, profiling and basic correlation and regression analysis on data before scope specific analysis and predictive modelling


## What have I done?
I've design the pipeline contract, the runner, the ingestor and the profiler. All these are subject to major refactoring before other features are introduced.

## Where did I stop?
Profiler stage.

## What do I understand about the architecture?
Each stage must have a custom execute function that peforms its stage specific task, each stage must return the context back to the pipeline adding to or collecting config data from it.
it's split into four stages.
i. ingester
ii. profiler
iii. preprocessor
iv. anlytics
each pipeline instance is subject to custom configurations based on the config-yaml but defaults to the default yaml if no custom configurations are passed.

## What don't I understand?
- I don't know.


## What should I investigate next?
- Generic Robust preprocessing 

## What is the smallest meaningful thing I can attempt tomorrow
- Study and implement the initial preprocessing tasks like normalization, standardization etc.