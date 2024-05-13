## Creating a Stage File

Create a JSON file for each stage of a benchmark. 

Always begin the file with a [`description`](Parameters#description). 

Set the catalog and schema using [`catalog`](Parameters#catalog) and [`schema`](Parameters#schema).

Use [`queries`](Parameters#queries) and [`query_files`](Parameters#queryfiles) to define the SQL queries to run in a stage. 

Use [`next`](Parameters#next) to define the order of stage files in a benchmark. 

For more information, see [Parameters](Parameters). 

### Defining the Order of Stages

Use the [`next`](Parameters#next) parameter in a stage file to define the order of stage files in a benchmark. 

For example, consider the four files ``stage1.json``, ``stage2.json``, ``stage3.json``, and ``stage4.json``: 

![a stage flow diagram](stage-flow.png)

* ``stage1.json`` has the following entry for ``next``: 

  ```json
  "next": [
    "stage2.json",
    "stage3.json"
  ]
  ```

  `stage2` and `stage3` are started in parallel when `stage1` completes.

  `stage2` and `stage3` inherit parameters from `stage1`. See [Inherited Parameters in Stage Files](Configuring-PBench#inherited-parameters-in-stage-files).

* ``stage2.json`` and ``stage3.json`` have the following entry for ``next``: 

  ```json
  "next": [
    "stage4.json"
  ]
  ```

  The first of `stage2` or `stage3` that completes starts `stage4`. 

  `stage4` inherits its parameters from the stage that starts it: 
  * if `stage3` completes before `stage2`, then `stage3` passes inheritable parameters to `stage4`
  * if `stage2` completes before `stage3`, then `stage2` passes inheritable parameters to `stage4`

  See [Inherited Parameters in Stage Files](Configuring-PBench#inherited-parameters-in-stage-files).

* ``stage4.json`` is the last stage of the benchmark run and has no ``next`` parameter entry. 


### Inherited Parameters in Stage Files

A child stage inherits some parameters from its parent stage if those parameters are not explicitly set in the child file. If a child stage has multiple parents, the child stage inherits those parameters from the first of the parent stages that finishes, which starts the child stage.

The parameters that a child stage inherits from a parent stage are: 

* [`abort_on_error`](Parameters#abortonerror)
* [`catalog`](Parameters#catalog)
* [`cold_runs`](Parameters#coldruns)
* [`save_column_metadata`](Parameters#savecolumnmetadata)
* [`save_json`](Parameters#savejson)
* [`save_output`](Parameters#saveoutput)
* [`schema`](Parameters#schema)
* [`session_params`](Parameters#sessionparams)
* [`timezone`](Parameters#timezone)
* [`warm_runs`](Parameters#warmruns)

Set a parameter to ``null`` to unset the value inherited from a parent stage.

> **_NOTE:_**  
``catalog`` and ``schema`` cannot be set to null.

New values for ``catalog``, ``schema``, ``session_params``, and ``timezone`` assigned in a stage are not applied unless a stage also sets ``StartOnNewClient = true``.

For more information, see [Parameters](Parameters).

## Creating a Query File

A query file is a file containing one or more - usually several - SQL queries that are called by the [query_files](Parameters#queryfiles) parameter of a stage file. For a query file example, see [query_01.sql](https://github.com/yzhang1991/pbench/blob/a1ad47a0fa68e41e4cb35961ad2dbc0f82d05685/benchmarks/tpc-ds/queries/query_01.sql). 

## Configuring InfluxDB and MySQL Connections 

Save the connection information for InfluxDB and MySQL databases in configuration files, then use those configuration files with `pbench run` with the `--influx` and `--mysql` command options.

### InfluxDB

> **_NOTE:_**  
An example configuration template for InfluxDB named `influxdb.template.json` can be found in the PBench repository.
Copy `influxdb.template.json` to the directory local to PBench and edit it as appropriate. 

Create a file named `influxdb.json` similar to the following example and edited as appropriate in the directory local to PBench. 

Use `--influx influxdb.json` with `pbench run` to call the new file.

```json 
{
  "url": "https://example.com)",
  "org": "myorg",
  "bucket": "benchmark",
  "token": "*******=="
}
```

### MySQL

> **_NOTE:_**  
An example configuration template for MySQL named `mysql.template.json` can be found in the PBench repository.
Copy `mysql.template.json` to the directory local to PBench and edit it as appropriate. 

Create a file named `mysql.json` similar to the following example and edited as appropriate in the directory local to PBench. 

Use `--mysql mysql.json` with `pbench run` to call the new file.

```json 
{
  "username": "presto",
  "password": "*******",
  "server": "localhost",
  "database": "test"
}
```

For more information, see [Running PBench](Running-PBench). 