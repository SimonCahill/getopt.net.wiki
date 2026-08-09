# Main commands and subcommands

Since version 1.1.0, getopt.net can parse an optional, single level of main commands. A main command is a bare argument such as `config`; its subcommands use the same getopt option syntax as the rest of the library.

For example:

```text
myapp --verbose config --create
myapp config --purge
myapp config --file settings.json
```

Main-command support is opt-in. If `GetOpt.Commands` is empty, parsing and generated help behave as they did in earlier releases.

## Defining commands

Use `MainCommand` to give each command its own `ShortOpts` string and `Option` array:

```csharp
var getopt = new GetOpt {
    AppArgs = args,

    // Global options are valid before the main command.
    ShortOpts = "hv",
    Options = new[] {
        new Option("help",    ArgumentType.None, 'h', "Display help."),
        new Option("verbose", ArgumentType.None, 'v', "Enable verbose output.")
    },

    Commands = new[] {
        new MainCommand(
            "config",
            "Manage application configuration.",
            "cpf:",
            new Option("create", ArgumentType.None,     'c', "Create configuration."),
            new Option("purge",  ArgumentType.None,     'p', "Purge configuration."),
            new Option("file",   ArgumentType.Required, 'f', "Use a configuration file.")
        )
    }
};
```

`MainCommand` supports object-initializer syntax as well:

```csharp
new MainCommand {
    Name = "config",
    Description = "Manage application configuration.",
    ShortOpts = "cp",
    Options = new[] {
        new Option("create", ArgumentType.None, 'c'),
        new Option("purge", ArgumentType.None, 'p')
    }
}
```

## Parsing and dispatching

Command selection is integrated into `GetNextOpt`. The command token itself is consumed internally; the call returns the first option belonging to that command. `SelectedCommand` identifies the active command while the application dispatches its options.

```csharp
var option = 0;

while ((option = getopt.GetNextOpt(out var optionArgument)) != -1) {
    if (getopt.SelectedCommand?.Name == "config") {
        switch (option) {
            case 'c':
                CreateConfiguration();
                break;
            case 'p':
                PurgeConfiguration();
                break;
            case 'f':
                LoadConfiguration(optionArgument!);
                break;
        }

        continue;
    }

    // No command has been selected yet, so these are global options.
    switch (option) {
        case 'h':
            Console.WriteLine(getopt.GenerateHelpText());
            break;
        case 'v':
            verbose = true;
            break;
    }
}
```

Global options are accepted before the main command. After selection, only that command's `ShortOpts` and `Options` are active. A configured command is not mandatory: an invocation containing only global options, such as `myapp --help`, remains valid. If the command is the last argument, `GetNextOpt` returns `-1` and `SelectedCommand` still contains the selected command.

All existing parsing features apply to command options, including required and optional arguments, GNU/POSIX syntax, Windows and PowerShell conventions, `--`, and parameter files.

## Culture-independent case matching

Command names and long-option names remain case-sensitive by default for compatibility. Enable `CaseInsensitiveMatching` to match them without regard to case using culture-independent ordinal rules:

```csharp
var getopt = new GetOpt {
    AppArgs = args,
    Commands = commands,
    CaseInsensitiveMatching = true
};
```

With this setting, `myapp CONFIG --CREATE` matches `config` and `create`. Short options remain case-sensitive, so `-c` and `-C` are still different options.

## Unknown and misspelt commands

Command errors follow `IgnoreInvalidOptions`, the same setting used for other invalid input.

When `IgnoreInvalidOptions` is `true` (the default), an unknown command makes `GetNextOpt` return `GetOpt.InvalidOptChar` (`'!'`) and places the entered command in `optionArgument`.

When `IgnoreInvalidOptions` is `false`, getopt.net raises one of two `ParseException` subclasses:

- `CommandMisspeltException` is raised when a nearby command spelling can be suggested.
- `CommandNotFoundException` is raised when no plausible command can be found.

Both exceptions expose the entered `Command` and a read-only `PossibleCommands` list. Suggestions use case-normalized Damerau-Levenshtein distance, so insertions, deletions, replacements and adjacent transpositions are handled.

```csharp
try {
    while (getopt.GetNextOpt(out _) != -1) {
        // Dispatch options here.
    }
} catch (CommandMisspeltException exception) {
    Console.Error.WriteLine(
        $"Unknown command '{exception.Command}'. " +
        $"Did you mean: {string.Join(", ", exception.PossibleCommands)}?"
    );
} catch (CommandNotFoundException exception) {
    Console.Error.WriteLine($"Unknown command '{exception.Command}'.");
}
```

For example, if `config` is configured, `myapp conifg --create` suggests `config`.

## Generated help

`GenerateHelpText` automatically includes commands. It adds `[command] [command options]` to the usage line and lists each command's options one four-space tab stop beneath it:

```text
Usage:
    myapp [options] [command] [command options]

Commands:
    config Manage application configuration.
        -c, --create   Create configuration.
        -p, --purge    Purge configuration.
        -f, --file     Use a configuration file.
```

Command options use the convention selected in `HelpTextConfig.OptionConvention` and follow `HelpTextConfig.MaxWidth` when descriptions wrap. Help can be generated for an application that has commands but no global options.

Complete C# and VB examples are available in the repository's `getopt.net.reference.cs` and `getopt.net.reference.vb` projects.
