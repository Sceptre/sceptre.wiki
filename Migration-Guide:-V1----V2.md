# Welcome

We are excited that you are planning on upgrading to Sceptre `v2`. There are
several backward incompatible changes so you will need to change your sceptre
project slightly. We recommend using source control for your project so that
you can branch and make your changes safely.

# Concepts and Terminology

## New Concepts & Terms

### Sceptre Context

Unless you go looking in the code, or you use Sceptre as a python module, you
won't need to worry about `SceptreContext`.

`SceptreContext` is a place where we hold information that is relevant to the
project, including references to the project paths such as the path to your
Sceptre project, templates path, config path, and the default names for your
configuration files.

If you are adding functionality to the CLI or you want to use Sceptre as
a module you will need to create a `SceptreContext` and pass it an absolute
path to your Sceptre project directory and the "command_path" - the path you
are going to execute commands on.

### Sceptre Plan

As with `SceptreContext` you shouldn't need to interact with `SceptrePlan` most
of the time.

A `SceptrePlan` takes a `SceptreContext` and constructs everything you will
need to execute a command against your project. After creating a `SceptrePlan`
you will be able to call all available methods for your stacks and access the
results from each stack. For example,

```python
plan = SceptrePlan(context)

plan.launch()

responses = plan.responses
```

### SceptrePlanExecutor

You won't be able to interact with the `SceptrePlanExecutor` directly but this
part of the code is responsible for taking a `SceptrePlan` and ensuring all
commands on every stack, are executed in the correct order, concurrently. The
executor algorithm focuses on correctness over maximal concurrency. It know
what to execute and when based on a `StackGraph` which is created when
a `SceptrePlan` is created.

### StackGraph

A `StackGraph` is a Directed Acyclic Graph where the nodes hold `Stack` objects
and the edges represent a "depends on" relationship. The graph is created when
a `SceptrePlan` is instantiated and is then used during the execution phase to
ensure that stack dependency relationships are complete and correct.
Previously, in `v1` stack dependencies were available between `Environments` and
even within `Environments` they could be temperamental, this concept resolves
this issue.

### StackActions

The `StackActions` class takes a `Stack` object and uses the
data held on the `Stack` when calling AWS. StackActions is used by the
`SceptrePlanExecutor`. To add new functionality you can add a method to
`StackActions` and it will become available to all `Stacks` in Sceptre.

## Changed Concepts & Terms

### Environment

An `Environment` is now referred to as a `StackGroup`. You can still structure
your project as you have in `v1` but under the hood Sceptre doesn't actually
create or store a `StackGroup` but it still respects cascading config etc.

### Stack

A `Stack` used to hold both the data and the functionality within the same class.
In `v2` a `Stack` is now a simple data class and the actions, such as `launch()`,
`delete()`, `update()` have been moved into `StackActions`

# Project Files

## Templates

The "templates" directory is now specified in SceptreContext and is used
throughout the code to point Sceptre directly at your templates folder of your
project.

The default value of the template folder, as in `v1`, is `templates/`. So by
default Sceptre will look for templates from `templates/`. This means you may
need to update your Stack files `template_path` value to remove the
`templates/` prefix from template paths.

For example, if a current Stack has the template path:

`templates/vpc.json` - where `templates/` is the root templates directory

This now becomes:

`vpc.json`

## Dependencies

Within Stacks you can define `dependencies`. In `v1` you could specify these
dependencies without a `.yaml` extension. This is no longer the case in `v2` and
you must specify the relative path to the stack, including the file extension.

For example, if the current dependency is defined as:

```yaml
dependencies:
  - dev/network/vpc
```

This should be changed to:

```yaml
dependencies:
  - dev/network/vpc.yaml
```

Furthermore, in `v1` you were able to reference dependencies without their path
if they were part of the same Environment. This is no longer the case and you
must specify the full relative path.

For example, if you currently have:

```yaml
dependencies:
  - vpc
```

You now must specify:

```yaml
dependencies:
  - dev/network/vpc.yaml
```

# CLI

The major changes that you are likely to encounter in `v2` are the changes to the
CLI.

## Usage:

`sceptre [OPTIONS] COMMAND [ARGS]...`

## Options:

- `--version` - Show the version and exit.
- `--debug` - Turn on debug logging.
- `--dir` - TEXT - Specify sceptre directory.
- `--output` - [yaml|json] - The formatting style for command output.
- `--no-colour` - Turn off output colouring.
- `--var` - TEXT - A variable to template into config files.
- `--var-file` - FILENAME - A YAML file of variables to template into config files.
- `--help` - Show this message and exit.

## Commands:

- `create` - Creates a stack or a change set.
- `delete` - Deletes a stack or a change set.
- `describe` - Commands for describing attributes of stacks.
- `estimate-cost` - Estimates the cost of the template.
- `execute` - Executes a change set.
- `generate` - Prints the template.
- `new` - Commands for initialising Sceptre projects.
- `launch` - Launch a stack or stack_group.
- `list` - Commands for listing attributes of stacks.
- `set-policy` - Sets stack policy.
- `status` - Print status of stack or stack_group.
- `update` - Update a stack.
- `validate` - Validates the template.

You can pass either an individual `Stack` such as:

`sceptre launch prod/eu/network.yaml`

or you can pass in a `StackGroup` such as:

`sceptre launch prod/eu`
