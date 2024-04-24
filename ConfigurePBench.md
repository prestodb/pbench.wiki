> **_NOTE:_**  
This page will contain an explanation of stages and how to define stages by creating JSON files, what directory to put them in, and how to tell PBench to use the custom stages. 
Delete this note before publishing.

## Creating a Stage File

Create a JSON file for each stage of a benchmark. 

See [Parameters](Parameters) for the format of stage JSON files. 

Always begin with a [`description`](https://github.com/prestodb/pbench/wiki/Parameters#description). 

A child stage inherits some parameters such as `catalog` and `schema` from its parent if those parameters are not explicitly set in the child file. If a child stage has multiple parents, the child stage inherits those parameters from the first of the parent stages that finishes, which starts the child stage.

## Configuring Influx, MySQL, and Pulumi Connections 

`pbench run` allows specifying configuration for InfluxDB, MySQL, and Pulumi. Create a file in the directory local to PBench similar to the following examples. 

Example InfluxDB configuration file `influx.json`:

```json 

```

Use `--influx influx.json` with `pbench run` to call this file.

Example MySQL configuration file `mysql.json`:

```json 

```

Use `--mysql mysql.json` with `pbench run` to call this file.

Example Pulumi configuration file `pulumi.json`:

```json 

```

Use `--pulumi pulumi.json` with `pbench run` to call this file.