The JSON parameters to define Pbench stages are: 

## AbortOnError

**Format**

`"abort_on_error": Boolean`

**Definition**

Set AbortOnError to ``true`` to cancel the context associated with this stage if an error occurs. This may abort some or all other running stages, and all future stages. This parameter and value are inherited by child stages. 

**Example:** 

`"abort_on_error": true`

## Catalog

**Format**

`"catalog": "catalog-name"`

**Definition**

The name of the catalog. 

This parameter and value are inherited by child stages. 

Note: New values for `catalog`, `schema`, and `session_params` assigned in a stage are not applied tn the Presto client until a stage
	also sets `StartOnNewClient = true`.

**Example:** 

`"catalog": "iceberg"`

## ColdRuns

**Format**

`"cold_runs": integer`

**Definition**

The number of cold runs to run. The default is ``1``. 

Note: Cold runs do not save column metadata regardless of the setting of `save_column_metadata`.

**Example:** 

`"cold_runs": 1`

## Description

**Format**

`"description": “Description of the JSON file.”`

**Definition**

The description parameter allows comments in the JSON files for PBench. JSON does not support comments, so comments in JSON are formatted as data pairs. For more information see [Comments Inside JSON - Commenting in a JSON File](https://www.freecodecamp.org/news/comments-in-json/).

PBench ignores ``description``: it is not read, processed, or output in any way by PBench. 

**Example:** 

`"description": "Specifies the catalog and the schema for TPC-DS Iceberg scale factor 1 TB partitioned."`

## ExpectedRowCounts

**Format**

```json
"expected_row_counts": {
  "file": [
    1,
    1,
    1
  ]
```

**Definition**

A map from [catalog.schema] to arrays of integers that are expected row counts for the queries that are run under different schemas. The queries in Queries are listed first, then QueryFiles. Use regexp as a key to match multiple [catalog.schema] pairs.

**Example:** 

```json
"expected_row_counts": {
  "tpcds_sf10000_": [
    100,
    2520,
    10
  ]
```

## Next

**Format**

```json
"next": [
    "child_1.json",
    "child_2.json"
  ]
```

**Definition**

Specifies an array of children stages. Children stages start in parallel with each other, after the parent stage finishes. 

**Example:** 

```json
"next": [
    "stage_2.json",
    "stage_3.json"
  ]
```

## Queries

**Format**

`formatexample`

**Definition**

If a stage has both Queries and QueryFiles, the queries in the Queries array are executed first, then the QueryFiles will be read and executed.

**Example:** 

`example`

## QueryFiles

**Format**

```json
"query_files": [
"file1",
"file2",
]
```

**Definition**

Definition

If a stage has both Queries and QueryFiles, the queries in the Queries array are executed first, then the QueryFiles will be read and executed.

**Example:** 

```json
"query_files": [
"queries/query_01.sql",
"queries/query_02.sql",
]
```

## RandomExecution

**Format**

`"random_execution": Boolean`

**Definition**

Randomly select queries to run until a certain number of queries or a specific duration has passed. 

Note: Expected row counts are not checked in RandomExecution mode.

**Example:** 

`"random_execution": true`

## RandomlyExecuteUntil

**Format**

`  "randomly_execute_until": "TIME"`

**Definition**

Specify a duration like `"1h"`, or an integer as the number of queries to execute before exiting.

**Example:** 

`  "randomly_execute_until": "15m"`

`  "randomly_execute_until": "700"` 

## SaveColumnMetadata

**Format**

`"save_column_metadata": Boolean`

**Definition**

Save a JSON file of the query result's column metadata in the `columns` field of Presto's query API response. This parameter and value are inherited by child stages. 

Note: Cold runs do not save column metadata. 

**Example:** 

`"save_column_metadata": true`

## SaveJson

**Format**

``"save_json": Boolean``

**Definition**

Set SaveJson to ``true`` to save the query's JSON to files in raw form after the query is executed.
This parameter and value are inherited by child stages. 

Note: A failed query automatically saves the query JSON regardless of this parameter's setting. 

**Example:** 

`"save_json": true`

## SaveOutput

**Format**

`"save_output": Boolean`

**Definition**

Set SaveOutput to ``true`` to save the query result to files in its raw form. 
This parameter and value are inherited by child stages. 

Note: Cold runs do not save output. 

**Example:** 

`"save_output": true`

## Schema

**Format**

`"schema": “schema-name`

**Definition**

The name of the schema.

This parameter and value are inherited by child stages. 

Note: New values for `catalog`, `schema`, and `session_params` assigned in a stage are not applied tn the Presto client until a stage
	also sets `StartOnNewClient = true`.

**Example** 

`"schema": "sf1"`

## SessionParams

**Format**

```json
"session_params": {
    "session-property-name": "session-property-value"
  }
```

**Definition**

Definition

This parameter and value are inherited by child stages. 

Note: New values for `catalog`, `schema`, and `session_params` assigned in a stage are not applied tn the Presto client until a stage
	also sets `StartOnNewClient = true`.

**Example:** 

```json
"session_params": {
    "iceberg.hive_statistics_merge_strategy": "USE_NULLS_FRACTION_AND_NDV"
  }
```

## StartOnNewClient

**Format**

`"start_on_new_client": Boolean`

**Definition**

Set StartOnNewClient to ``true`` for this stage will create a new client to execute itself. Each client has its own set of client information, tags, session properties, user credentials, and other parameters. 

Note: This parameter and value are not inherited by child stages. 


**Example:** 

`"start_on_new_client": true`

## WarmRuns

**Format**

`"warm_runs": integer`

**Definition**

The number of query runs to perform after the specified number of cold runs. The default value is ``0``. 

**Example:** 

`"warm_runs": 2`
