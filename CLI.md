Sceptre's CLI is implemented in the file `sceptre/cli.py`. It is written using the [Click](http://click.pocoo.org/6/) library.

The main point of entry to the CLI is the function `cli()`. Sceptre's commands are defined as top-level functions, marked as cli commands with the decorator `@cli.command`.

Most CLI commands are thin wrappers around functionality defined in the `Environment` or `Stack` classes. In general, most core logic should not be implemented in this module. The exception to this is for logic only relevant to the CLI. For example, the prompts which confirm whether the user really wants to delete a stack are implemented at the CLI level.