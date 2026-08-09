# FAQs

 - Does this library work with VB.Net?

> Yes, it does!<br >
> You can checkout the reference implementation [here!](https://github.com/SimonCahill/getopt.net/tree/35ac77914eff068edf3ebc2ef4cf67671258b630/getopt.net.reference.vb)

 - Is there a reference implementation?

> Yes, [here!](https://github.com/SimonCahill/getopt.net/tree/35ac77914eff068edf3ebc2ef4cf67671258b630/getopt.net.reference.cs)

 - Can I use getopt.net in my commercial application?

> Yes, in accordance with the BSD 3-clause license, you may use getopt.net in your commercial application.

 - Is this library cross platform?

> Yes, getopt.net has no internal dependencies, other than .net. It runs flawlessly on Windows, macOS and Linux.
> The tests here in the GitHub Workflows run on Ubuntu.

 - Can I disable all exceptions for a true-`getopt`-like feeling?

 > Beginning with v0.5.1 yes, you can set `AllExceptionsDisabled = true` and this will disable all exceptions thrown by GetOpt.<br >
 > The same goes for enabling all exceptions. If you want exceptions to be thrown with each error, set `AllExceptionsDisabled = false`.<br >
 > For more control, please use the `IgnoreXXX` properties in the GetOpt class.

 - Does getopt.net support Powershell-style arguments?

 > Beginning with v0.7.0 yes!
 > Powershell-style arguments are an addition which can be optionally enabled.
 > Using Powershell-style arguments does not impact detection of short options!

 - Can I build a Git-style command-line interface?

 > Beginning with v1.1.0, yes. Add `MainCommand` instances to `GetOpt.Commands`; each main command can define its own `ShortOpts` and `Options`. See [Main Commands and Subcommands](main-commands-and-subcommands).

 - Can getopt.net suggest a command when a user makes a typo?

 > Yes. With `IgnoreInvalidOptions = false`, a plausible typo raises `CommandMisspeltException` with a read-only `PossibleCommands` list. An unrelated command raises `CommandNotFoundException`. Set `CaseInsensitiveMatching = true` if command and long-option casing should be ignored.
