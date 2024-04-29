> **_NOTE:_**  
This page will explain the command flags to use with PBench for `pbench run`, starting with `-s`, `-o`, and the use of directory paths to json files. 

> Explain everything in the command example on [QuickStart](QuickStart), then add other flags and their use instructions. Include examples and explanations of the examples - how are they different? 

> show the -h output first as a table of contents, then present the options in the same order as in the -h output. 

> Delete this note before publishing.

## pbench run Options

Run `./pbench run --help` to see the online help for `pbench run`. 

```
Run a benchmark that is defined by a sequence of JSON configuration files.

Usage:
  pbench run [flags] [list of root-level benchmark stage JSON files]

Flags:
  -c, --comment string       Add a comment to this run (optional)
  -h, --help                 help for run
      --influx string        InfluxDB connection config for run recorder (optional)
      --mysql string         MySQL connection config for run recorder (optional)
  -n, --name string          Assign a name to this run. (default: "<main stage name>-<current time>")
  -o, --output-path string   Output directory path (default "current directory")
  -p, --password string      Presto user password (optional)
      --pulumi string        (only works when a MySQL run recorder is specified) Pulumi API config for storing deployment details with MySQL (optional)
  -k, --rand-skip int        Skip the first N random selections from the sequence (optional)
  -e, --seed int             Random seed for randomized execution (default 1712866111317118)
  -s, --server string        Presto server address (default "http://127.0.0.1:8080")
  -u, --user string          Presto user name (default "pbench")
```
> **_NOTE:_**  
On OS X when PBench is first run, a message may be displayed similar to the following: 
`“pbench_arm64” can’t be opened because Apple cannot check it for malicious software.”`
To permit PBench to run, follow the steps in [Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).


### `-c, --comment string` (optional)

Add a comment to this run that is saved to a MySQL or InfluxDB database. Must use `--influx string` or `--mysql string` with `-c`. 

### `-h, --help`

Display the help for `pbench run`. 

### `--influx string` (optional)

InfluxDB connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--influx influx.json`. Optionally, add a comment saved to the database using `-c`. See [Configuring Influx and MySQL Connections](https://github.ibm.com/lakehouse/pbench/wiki/ConfigurePBench#configuring-influx-and-mysql-connections). 

### `--mysql string` (optional)

MySQL connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--mysql mysql.json`. Optionally, add a comment saved to the database using `-c`. See [Configuring Influx and MySQL Connections](https://github.ibm.com/lakehouse/pbench/wiki/ConfigurePBench#configuring-influx-and-mysql-connections). 

### `-n, --name string`

Assign a name to the benchmark run. 

The default run name is `<main stage name>_<current time>`. 

The output files are saved to a directory named either `<main stage name>_<current time>` or the name assigned with `-n`. This directory is in either the current directory or the directory defined by `-o`. 

See [-o](https://github.com/prestodb/pbench/wiki/RunPBench#-o---output-path-string) for examples of `pbench run` with `-o` and `-n`. 

### `-o, --output-path string`

The directory to write the benchmark output files to, relative to the current directory that `pbench run` is run from. 

The default is the current directory. 

If the specified directory does not exist, it is created. 

Examples:

* `pbench run` saves the output to `<current directory>/<main stage name>-<current time>`, because of the defaults for `-o` and `-n`.
* `pbench run -o pbench_results` saves the output to the directory `pbench_results/<main stage name>-<current time>`.
* `pbench run -n today` saves the output to `<current directory>/today`.
* `pbench run -o pbench_results -n today` saves the output to `pbench_results/today`.

### `-p, --password string` (optional)

Password for the Presto server. 

### `--pulumi string` (optional)

Pulumi API connection configuration for run recorder. For example, if the configuration is in a JSON file in the local directory, this option would be `--pulumi pulumi.json`.

Using `--pulumi` requires a MySQL connection configuration specified with `--mysql`. 

### `-k, --rand-skip int` (optional)

Skip the first `int` selections from the random sequence.

### `-e, --seed int`

Random seed for randomized execution. Specify the source seed to reproduce the same random sequence. 

The default seed value is 1712866111317118.

### `-s, --server string`

The Presto server address. The default is `http://127.0.0.1:8080`. 

### `-u, --user string`

Username for the Presto server. The default username is `pbench`. 

### `[list of root-level benchmark stage JSON files]`
Include one or more stage JSON files that PBench combines to run the benchmark. 

Note: Because PBench combines the stage JSON files to define the benchmark, the base folder used to evaluate relative paths in all of the stage JSON files. For example, in the `benchmarks` directory, running the command 

`pbench run java.oss.json tpc-ds/sf10.json tpc-ds/ds_power.json xyz.json`

uses `benchmarks` as the base directory to evaluate all relative paths in all of the stage JSON files. 
