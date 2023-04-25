Since v0.8.0, getopt.net also supports passing paramfile arguments to your application.

This feature is inspired by applications such as GCC, which also allows this feature.<br>
Paramfiles are for complex applications which can take a large amount of options and arguments to manipulate their behaviour.

The syntax for passing paramfiles to getopt is using the at symbol: `@`.<br>
Simply prefix the path to a param file with an `@` and pass it to your command-line!

## Paramfile Structure

Paramfiles are simple to use and create. The file extension does not matter.

Simple add any amount of short options to a single line as you would via the command line, or an option with an argument.

### Example

These examples may or may not represent real-world command-line application calls!
However, each line represents a single line passed to getopt.net via `AppArgs`!

Depending on how you configured getopt.net, Powershell and Windows conventions are also supported!

```
--config /path/to/config.cfg
-cvzRf./myfile.txt
-log-path /var/log/myapp
/windows-specific-option
```

## Enabling Paramfile Support

To enable support for paramfiles, simply add `AllowParamFiles = true` to your `GetOpt` init.

```csharp
var getopt = new GetOpt {
    AllowParamFiles = true,
    AppArgs = args,
    Options = new[] {
        new Option("opta", ArgumentType.None, 'a'),
        new Option("optb", ArgumentType.None, 'b'),
        // ...
    }

    // Optionally enable support for Windows and Powershell conventions
    AllowPowerShellConventions = true,
    AllowWindowsConventions = true
};
```

## Passing paramfiles

getopt.net does not limit the amount of Paramfiles passed to it.<br >
If you or your users feel the need to split complex argument structures into separate files, getopt.net allows this.

As mentioned above, simply prefix the path(s) to your paramfile(s) with an `@` and pass them.

### On Windows

```bash
myapp.exe @C:\Users\myuser\paramfile1 @C:\Users\myuser\paramfile2.txt
```

### On *nixes

```bash
myapp @/home/myuser/paramfile1 @/usr/share/myapp/generic_helpful_args
```