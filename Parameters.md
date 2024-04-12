# Parameters

The JSON parameters to define Pbench stages are: 

## AbortOnError

**Format**

`"abort_on_error": Boolean`

**Definition**

If AbortOnError is set to true, the context associated with this stage will be canceled if an error occurs. This may abort some or all other running stages, and all future stages. This parameter and value are inherited by child stages. 

**Example:** 

`"abort_on_error": true`

## Catalog

**Format**

`"catalog": "catalog-name"`

**Definition**

The name of the catalog. 

**Example:** 

`"catalog": "iceberg"`

## ColdRuns

**Format**

`"cold_runs": integer`

**Definition**

Definition

**Example:** 

`"cold_runs": 1`

## Description

**Format**

`"description": “Description of the JSON file.”`

**Definition**

The description parameter allows comments in the JSON files for PBench. JSON does not support comments, so comments in JSON are formatted as data pairs. For more information see [Comments Inside JSON - Commenting in a JSON File](https://www.freecodecamp.org/news/comments-in-json/).

PBench ignores the description parameter, the description is not read, processed, or output by PBench. 

**Example:** 

`"description": "Specifies the catalog and the schema for TPC-DS Iceberg scale factor 1 TB partitioned."`

## ExpectedRowCounts

**Format**

`formatexample`

**Definition**

Definition

**Example:** 

`example`

## Queries

**Format**

`formatexample`

**Definition**

Definition

If a stage has both Queries and QueryFiles, the queries in the Queries array will be executed first then
the QueryFiles will be read and executed.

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

**Example:** 

```json
"query_files": [
"queries/query_01.sql",
"queries/query_02.sql",
]
```

## RandomExecution

**Format**

`"random_execution": Boolean,`

**Definition**

Definition

**Example:** 

`"random_execution": true`

## RandomlyExecuteUntil

**Format**

`  "randomly_execute_until": "TIME"`

**Definition**

Definition

**Example:** 

`  "randomly_execute_until": "15m"`

## SaveColumnMetadata

**Format**

`formatexample`

**Definition**

Definition

**Example:** 

`example`

## SaveJson

**Format**

`formatexample`

**Definition**

Definition

**Example:** 

`example`

## SaveOutput

**Format**

`"save_output": Boolean`

**Definition**

Definition

**Example:** 

`"save_output": true`

## Schema

**Format**

`"schema": “schema-name`

**Definition**

The name of the schema.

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

Definition

**Example:** 

`"start_on_new_client": true`

## WarmRuns

**Format**

`"warm_runs": integer`

**Definition**

Definition

**Example:** 

`"warm_runs": 2`
