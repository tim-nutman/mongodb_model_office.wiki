# Welcome to the mongodb_model_office wiki!

The Model Office Demo for MongoDB SAs id designed to be a base platform to enable demonstrations of RDBMS Systems of Record data being offloaded to MongoDB for downstream consumption.

## Current Status
*Currently work in progress moving toward MVP*

## Why??

The majority of *Operational Data Layer* projects have a common pattern at their heart. One or more relational/tabular data sources (performing a System of Record role) with a form of either (near) real-time or batch copy of data changes (*Change Data Capture*) with a transform and load into a more flexible, scalable and highly available data layer which is easier to consume for downstream applications - typically digital in nature such as web/mobile applications that leverage microservices.

As part of the MVP a banking themed set of schemas have been created to simlaute cutomers records, product definitions, products held, balances and transactions.