This page presents the online help for all pbench commands.

## pbench

Run `./pbench --help` to see the online help for `pbench`.

```
Tool for running Presto benchmarks

Usage:
  pbench [command]

Available Commands:
  cmp         Compare two query result directories
  completion  Generate the autocompletion script for the specified shell
  forward     Watch incoming query workloads from the first Presto cluster (cluster 0) and forward them to the rest clusters.
  genconfig   Generate benchmark cluster configurations
  genddl      Generate DDL scripts based on a config file
  help        Help about any command
  loadjson    Load query JSON files into event listener database and run recorders
  queryplan   Parse query plan
  replay      Replay workload from a CSV file
  round       Round the decimal values in the benchmark query output files for easier comparison.
  run         Run a benchmark
  save        Save table information for recreating the schema and data

Flags:
  -h, --help   help for pbench

Use "pbench [command] --help" for more information about a command.
```
## pbench cmp

For more information about `pbench cmp` see  [Comparing Benchmarks](Comparing-Benchmarks).

Note: `pbench cmp` is an experimental feature that is not included in the default builds in [Releases](https://github.com/prestodb/pbench/releases).

Run `./pbench cmp --help` to see the online help for `pbench cmp`.

```
Compare two query result directories

Usage:
  pbench cmp [flags] [directory 1] [directory 2]

Flags:
  -r, --file-id-regex string   regex to extract file id from file names in two directories to find matching files to compare (default ".*(query_\\d+)(?:_c0)?(?:_ordered)?\\.output")
  -h, --help                   help for cmp
  -o, --output-path string     diff output path (default "./diff")
```

## pbench completion

Run `./pbench completion --help` to see the online help for `pbench completion`.

```
Generate the autocompletion script for pbench for the specified shell.
See each sub-command's help for details on how to use the generated script.

Usage:
  pbench completion [command]

Available Commands:
  bash        Generate the autocompletion script for bash
  fish        Generate the autocompletion script for fish
  powershell  Generate the autocompletion script for powershell
  zsh         Generate the autocompletion script for zsh

Flags:
  -h, --help   help for completion

Use "pbench completion [command] --help" for more information about a command.
```

## pbench forward

Run `./pbench forward --help` to see the online help for `pbench forward`.

```
Watch incoming query workloads from the first Presto cluster (cluster 0) and forward them to the rest clusters.

Usage:
  pbench forward [flags]

Flags:
      --dry-run                  Turning on dry run will only show the queries but not sending them to the target server.
  -x, --exclude stringArray      Regular expressions to filter queries to forward
      --force-https bools        Force all API requests to use HTTPS (default [false])
  -h, --help                     help for forward
  -n, --name string              Assign a name to this run. (default: "forward_<current time>")
  -o, --output-path string       Output directory path (default "current directory")
  -p, --password stringArray     Presto user password (optional)
  -i, --poll-interval duration   Interval between polls to the source cluster (default 5s)
  -r, --replace stringArray      Pairs of regular expressions to match pattern in the query and the replacement expression.
                                 Use $1, $2, ... to reference capture groups. This will be applied after filters.
  -m, --schema-mapping strings   Pairs of schema names to establish schema mapping relationships for schema replacement
                                 when forwarding queries. You can specify something like -m schema1,schema2
  -s, --server stringArray       Presto server address (default [http://127.0.0.1:8080])
  -u, --user stringArray         Presto user name (default [pbench])
```

The `forward` command monitors query workloads on a source Presto cluster and replays them on one or more target clusters. The first `--server` is the source cluster (cluster 0); additional `--server` entries are target clusters.

Use `--exclude` to filter out queries matching specific patterns. Use `--replace` to modify queries before forwarding (e.g., changing table names). Use `--schema-mapping` to remap schema names between clusters.

## pbench genconfig

For more information about `pbench genconfig` see  [Generating Benchmark Configurations](Generating-Benchmark-Configurations).

Run `./pbench genconfig --help` to see the online help for `pbench genconfig`.

```
Generate benchmark cluster configurations

Usage:
  pbench genconfig [flags] [directory to search recursively for config.json]
  pbench genconfig [command]

Available Commands:
  default     Print the built-in default generator parameter file.

Flags:
  -h, --help                    help for genconfig
  -p, --parameter-file string   Specifies the parameter file. Use built-in defaults if not specified.
  -t, --template-dir string     Specifies the template directory. Use built-in template if not specified.

Use "pbench genconfig [command] --help" for more information about a command.
```

## pbench genddl

Run `./pbench genddl --help` to see the online help for `pbench genddl`.

```
Generate DDL scripts based on a config file

Usage:
  pbench genddl [config file]

Flags:
  -h, --help   help for genddl
```

## pbench help

Run `./pbench help --help` to see the online help for `pbench help`.

```
Help provides help for any command in the application.
Simply type pbench help [path to command] for full details.

Usage:
  pbench help [command] [flags]

Flags:
  -h, --help   help for help
```

For example, the two commands

* `pbench genconfig default --help`
* `pbench help genconfig default`

return the same output:

```
Print the built-in default generator parameter file.

Usage:
  pbench genconfig default

Flags:
  -h, --help   help for default
```

## pbench loadjson

Run `./pbench loadjson --help` to see the online help for `pbench loadjson`.

```
Load query JSON files into event listener database and run recorders

Usage:
  pbench loadjson [flags] [list of files or directories to process]

Flags:
  -c, --comment string       Add a comment to this run (optional)
  -x, --extract-plan         Extract the plan JSON from query JSON then save them to the output path
  -h, --help                 help for loadjson
      --influx string        InfluxDB connection config for run recorder (optional)
      --mysql string         MySQL connection config for event listener and run recorder (optional)
  -n, --name string          Assign a name to this run. (default: "load_<current time>")
  -o, --output-path string   Output directory path (default "current directory")
  -P, --parallel int         Number of parallel threads to load json files (default 10)
  -r, --record-run           Record all the loaded JSON as a run
```
The default for `-P` varies, as its default is the number of CPU cores on the system.

Use `--extract-plan` to extract the query plan JSON from each query info file and save it as a separate `.plan.json` file in the output directory. This is useful for offline plan analysis without needing a MySQL database.

## pbench queryplan

Run `./pbench queryplan --help` to see the online help for `pbench queryplan`.

```
Read a CSV file, parse the "query plan" column, and write the JOIN information into a JSON file

Usage:
  pbench queryplan [flags] <CSV file>

Flags:
  -c, --column int      The column index for the Query Plans in the CSV file (index starts with 0)
  -H, --has-header      contain the header line or not (default true)
  -h, --help            help for queryplan
  -o, --output string   Output JSON file (default "queryplan.json")
```

## pbench replay

Run `./pbench replay --help` to see the online help for `pbench replay`.

```
Replay workload from a CSV file
The fields in the CSV file are:
"query_id","create_time","wall_time_millis","output_rows","written_output_rows","catalog","schema","session_properties","query"
We also expect the queries in this CSV file are sorted by "create_time" in ascending order.

Usage:
  pbench replay [flags] [workload csv file]

Flags:
      --force-https          Force all API requests to use HTTPS
  -h, --help                 help for replay
  -n, --name string          Assign a name to this run. (default: "replay_<current time>")
  -o, --output-path string   Output directory path (default "current directory")
  -P, --parallel int         Maximum number of concurrent queries to replay (default 150)
  -p, --password string      Presto user password (optional)
  -s, --server string        Presto server address (default "http://127.0.0.1:8080")
  -u, --user string          Presto user name (default "pbench")
```

> **_NOTE:_** The default value for `-P` (150) is suitable for most workloads. If the recorded customer workload has a higher server concurrency level, you should increase this value to match. Otherwise, the replay will artificially throttle the workload and the timing will not accurately reflect the original traffic pattern.

## pbench round

Run `./pbench round --help` to see the online help for `pbench round`.

Note: `pbench round` is an experimental feature that is not included in the default builds in [Releases](https://github.com/prestodb/pbench/releases).

```
The program will try to match every column in the first row to see which column has matching decimal.

After processing the first row, it will only look at the matched columns. So if the overly long decimal only appears from the second row, this might not work properly.

A PR was opened to fix the native/Java decimal precision discrepancy but so far it does not work quite well:

https://github.com/facebookincubator/velox/pull/7944

Usage:
  pbench round [flags] [list of files or directories to process]

Flags:
  -e, --file-extension stringArray   Specifies the file extensions to include for processing (including the dot). You can specify multiple file extensions. (default [.output])
  -f, --format string                Specifies the format of the files. Accepted values are: "csv" or "json" which is the output file from the "run" command (default "json")
  -h, --help                         help for round
  -p, --precision int                Decimal precision to preserve. (default 12)
  -r, --recursive                    Recursively walk a path if a directory is provided in the arguments.
  -i, --rewrite-in-place             When turned on, we will rewrite the file in-place. Otherwise, we save the rewritten file separately.
```

## pbench run

For more information about `pbench run`, see [Running PBench](Running-PBench).

## pbench save

Run `./pbench save --help` to see the online help for `pbench save`.

```
Save table information for recreating the schema and data

Usage:
  pbench save [flags] [list of table names]

Flags:
      --catalog string        Catalog name
  -f, --file string           CSV file to read catalog,schema,table
      --force-https           Force all API requests to use HTTPS
  -h, --help                  help for save
  -n, --no-analyze            Do not run additional queries to analyze table when stats were missing.
  -o, --output-path string    Output directory path (default "current directory")
  -P, --parallel int          Number of parallel threads to save table summaries. (default 10)
  -p, --password string       Presto user password (optional)
      --schema string         Schema name
  -s, --server string         Presto server address (default "http://127.0.0.1:8080")
      --session stringArray   Session property (property can be used multiple times; format is
                              key=value; use 'SHOW SESSION' in Presto CLI to see available properties)
      --trino                 Use Trino protocol
  -u, --user string           Presto user name (default "pbench")
```

The default for `-P` varies, as its default is the number of CPU cores on the system.