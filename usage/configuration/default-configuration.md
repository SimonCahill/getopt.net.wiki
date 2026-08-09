By default, getopt.net has some configurations set. These defaults are aimed to make your life - and the lives of your users - easier.

getopt.net is designed to be highly configurable, so you can parse your arguments **exactly** how you want.

# Options

The following options are the only options present in getopt.net.
Below, each option will be briefly described and its default value will be noted.

| Option name               | Default Value | Description                       |
|---------------------------|---------------|-----------------------------------|
| `DoubleDashStopsParsing`  |  `true`       | By default, getopt.net will stop parsing options when "--" is encountered in `AppArgs`. |
| `OnlyShortOpts`           |  `false`      | If set to `true`, getopt.net will only parse short options and will ignore any long options. |
| `IgnoreEmptyOptions`      |  `true`       | If set to `true`, getopt.net will ignore empty command-line arguments and will return `0x00` to indicate an empty option |
| `IgnoreMissingArgument`   |  `false`      | If set to `true`, getopt.net will ignoring missing required arguments and will return '?'. If set to `false`, getopt.net will throw a `ParseException`. |
| `IgnoreInvalidOptions`    |  `true`       | If set to `true`, getopt.net will ignore any non-option values passed via `AppArgs` and will return `(char)1`. If set to `false`, getopt.net will throw a `ParseException`. |
| `IgnoreEmptyAppArgs`      |  `true`       | If set to `true`, getopt.net will ignore if `AppArgs` is empty. If `false`, then getopt.net will throw a `ParseException`. |
| `AllExceptionsDisabled`   | `false`       | Either enables or disables all exceptions completely. |
| `Commands`                | Empty array   | Defines optional main commands and the getopt-style options belonging to each command. |
| `CaseInsensitiveMatching` | `false`       | Enables culture-independent, case-insensitive matching for command and long-option names. Short options remain case-sensitive. |

`SelectedCommand` is a read-only runtime property. It is `null` until `GetNextOpt` consumes a configured main command, then identifies the active command while its options are parsed. See [Main Commands and Subcommands](main-commands-and-subcommands) for complete examples.
