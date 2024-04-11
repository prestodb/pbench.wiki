# Run PBench

> **_NOTE:_**  
This page will explain the command flags to use with PBench for 'pbench run`, starting with -s, -o, and the use of directory paths to json files. Begin by explaining everything in the command example on [QuickStart](QuickStart), then add other flags and use instructions. 
Delete this note before publishing.

Run PBench with no options to see the online help. 

`./pbench run` 

displays: 

```
Tool for running Presto benchmarks

Usage:
  pbench [command]

Available Commands:
  cmp         Compare two query result directories
  completion  Generate the autocompletion script for the specified shell
  gen-config  Generate benchmark cluster configurations
  help        Help about any command
  round       Round the decimal values in the benchmark query output files for easier comparison.
  run         Run a benchmark

Flags:
  -h, --help   help for pbench

Use "pbench [command] --help" for more information about a command.
```

> **_NOTE:_**  
On OS X when PBench is first run, a message may be displayed similar to the following: 
`“pbench_arm64” can’t be opened because Apple cannot check it for malicious software.”`
To permit PBench to run, follow the steps in [Open a Mac app from an unidentified developer](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unidentified-developer-mh40616/mac).
