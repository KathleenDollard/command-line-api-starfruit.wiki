If you're working with the GeneralAppModel for System.CommandLine, you play one or more of these roles:

* End user with a CLI app– normal, System.CommandLine artifacts
* CLI Creator- use a model – use depends entirely on rules
  * There is a common encompassing set of model rules
* Declarer of Rues for application models (changing the Strategy)
  * Rules for independent decision points are managed independently
  * Rules can be added, removed or configures, like the “Arg” prefix for arguments
* Rule Creator wanting to replace or extend existing rules (less common)
  * Example: We don’t yet have a rule for strongly typed attributes instead of names
* Create new technology Specific Layer (even less common)
  * Example: We want a model that uses Roslyn for design time construction


