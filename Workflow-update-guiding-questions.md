# What changed

Example: We got an update from the data partner saying that they would now provide submarkets in their rental and sales index data. They also provided us with a new URL for the data.


# Investigating upstream changes
What seems like a simple change (just adding a field) typically hides many other upstream changes:

1. Where does the data come from (source/url changes)?
2. Is this source stable over time? Does it include versioning?
3. What is the update cycle? Do we need to account for that when constructing URLs to pull from?
4. What is the file format?
5. What is the table format? What does each record represent?
6. What columns are included in the data?
7. Do any above changes apply to historical data, too?

# Integrating the upstream changes into our workflow

## Extracting source data — done in bash or python
1. Getting the data from the source
    1. Where do we pull/download from? Do we have to change the URL/source paths?
2. What columns can we now expect from the source data? What columns to we need in order to build our final product?
3. Preprocessing — merging input datasets, pivoting, etc.
    1. Does the input data come from more than one table? How do we combine them?
    2. Do we need to pivot the data? Does a single record represent what we want it to represent?
4. Which columns do we want to transfer from our bash/python data download step to Postgres?

## Creating tables in the Postgres database
1. To transfer data from bash/python to Postgres, we rely on standard output. Keep in mind:
    1. Anything that gets “printed” in the download steps will be read as data in the transfer. Be careful about adding print statements or any upstream command that doesn’t have a “quiet” flag!
    2. Order of columns matters, since we don’t parse the column names.
    3. If we’re adding columns, removing columns, or changing the order, we need to change our table definitions.
    4. We can only do one data-out/data-in transfer at a time. If there is more than one input dataset that needs to get transferred to Postgres, this means we need to split the process into two different workflows.
2. How many output tables are we creating? Do these tables rely on the same input data? If so, it might make more sense to keep one workflow, and create “views” of the data that will get exported as different outputs.
3. Do we need to do any new filtering, aggregation, column mapping, etc?

## Exporting tables
1. How many CSVs are we exporting and what are they called?
2. Are we exporting shape files?
3. Is there supplemental data we need to provide for the user? Is it static or does it also need to get updated according to a schedule?

## Data upload
1. Do we need to add new datasets to SharePoint?
2. Does the documentation still reflect each dataset?

## Automation
1. Has the update cycle changed? If so, do we need to adjust the scheduler to run our workflow?

