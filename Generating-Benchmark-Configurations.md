## pbench genconfig Commands and Options 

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
### default

PBench's default configuration is in the `params.json` file in the PBench repository. 

`pbench genconfig default` displays the contents of `params.json`. 

### `-h, --help`

Display the help for `pbench genconfig`. 

### `-p, --parameter-file string`

### `-t, --template-dir string`

## Using pbench genconfig

