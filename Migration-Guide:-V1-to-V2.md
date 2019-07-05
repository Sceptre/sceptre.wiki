# Welcome

We are excited that you are planning on upgrading to Sceptre `v2`. There are
several backward incompatible changes so you will need to change your sceptre
project slightly. We recommend using source control for your project so that
you can branch and make your changes safely.


# Project Loading Behaviour

An important difference that exists between `v1` and `v2` is how a Sceptre project is loaded. In `v1` Stacks were loaded "on-the-fly" and only Stacks that were related to a given `environment` were loaded. In `v2`, in order to fully understand dependencies, the entire Sceptre project is loaded "up front" regardless of what the command is.

This change in project loading behaviour does mean that all Stacks in a project must be valid `v2` Stacks before you can launch a command. Whilst upgrading please keep this in mind. On the plus side, once this is done, we can offer _strictly_ correct dependencies and ensure that all Stacks are valid before launching, rather than finding out at run time. 

# Project Files

## Stack Config


### template_path

Template paths are now resolved relative to the `templates/` directory by default (see also `SceptreContext` below). This means you may need to update your Stack files' `template_path` value to remove the `templates/` prefix from template paths.

For example, if a current Stack has the template path:

`templates/vpc.json` - where `templates/` is the root templates directory

This now becomes:

`vpc.json`


### stack_tags

`stack_tag` remain the same in v2. 

### dependencies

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
# in dev/network/stack.yml
dependencies:
  - vpc
```

You now must specify:

```yaml
# in dev/network/stack.yml
dependencies:
  - dev/network/vpc.yaml
```

### !stack_output

You will now need to specify `.yaml` at the end of the stack that you wish to get the output from. For example, in version one you specify a stack_output resolver as:

`!stack_output infrastructure::VpcId`

in version 2 this becomes:

`!stack_output infrastructure.yaml::VpcId`

If you stack is in a `stack_group` such as:

`prod/eu/infrastructure.yaml`

You will need to specify the path to that output stack e.g.

`!stack_output prod/eu/infrastructure.yaml::VpcId`

It is important to check that your `!stack_output` resolvers contain the proper path from `config` to the output of the stack you want. Sceptre v2 will not infer the stack based on the filename alone.

### iam_role / profile 

IAM role attribute has been deprecated in favour of profiles, if your config file had the following attribute:

`iam_role: arn:aws:iam::123456789012:role/ExampleRole`

This now becomes:

`profile: my-profile`

Where the AWS config file contains the following:
```
[default]
...

[profile my-profile]
role_arn = arn:aws:iam::123456789012:role/ExampleRole
source_profile = default
```

By default the config file resides under `~/.aws/config` but can be changed via `AWS_PROFILE` environment variable.

More information on AWS config files can be found [here](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html#aws-config-file)

## Credentials precedence
1. Environment variable credentials (`AWS_SECRET_ACCESS_KEY`, `AWS_ACCESS_KEY_ID` and `AWS_SESSION_TOKEN`)
2. Stack profile
3. Local credentials


## StackGroup Config

In version 1 the `Environment` (now `StackGroup`) config was accessible as a parameter on `Stack` via `environment_config`. In version 2 we have completely removed `Environment` from the project. Now supported attributes from `config.yaml` are accessible directly on the `Stack`. For example, the following attributes can be contained in `StackGroup` config (`config.yaml`):

- project_code (required)
- region (required)
- profile (optional)
- template_bucket_name (optional)
- template_key_prefix (optional)
- require_version (optional) 

Can now be accessed by:

`stack.region`, `stack.project_code`, `stack.profile` etc.

>Note: `iam_role` that was previously accessible from `environment_config` is now depreciated and removed from the project. 

The non-supported stack_group_config keys (any not listed above) can be accessed by using `stack_group_config.<config_key>`. This is equivalent to `environment_config` in v1. For example, if you the following `config.yaml`

```yaml
region: "eu-west-2"
project_code: "my-project"
lambda_project_key: "my-lambda-project-key"
```

In version 2 you would access these in a Stack config like:

```
{{ region }}
{{ project_code }}
{{ stack_group_config.lambda_project_key }}
```

And through the Sceptre Python API as:

```python
stack.region
stack.project_code
stack.stack_group_config.lambda_project_key
```

# Templates

In `v1` you were able to reference `environment_path` as part of a template value. For example, if you executed the command `sceptre launch-env eu-west-2/dev` you could reference a part of this is the template as:

```yaml 
# v1
...
region: {environment_path.0} . # returns 'region: eu-west-2'
...
```

In `v2` `environment_path` is now referenced as `command_path`. Following the example above, the cli command would need to be `sceptre launch eu-west-2/dev` and your template now needs to be:

```yaml 
# v2
...
region: {command_path.0} . # returns 'region: eu-west-2'
...
```

# Custom Hooks and Resolvers

Any custom Hooks and Resolvers will need to be made into a simple pip installable module by including a `setup.py` 
in the directory for the hook or resolver. For example, 

setup.py

```python 
from setuptools import setup

setup(
    name='custom_hook',
    py_modules=['<custom_hook_name>'],
    entry_points={
        'sceptre.hooks': [
            'custom_hook = custom_hook:CustomHook',
        ],
    }
)
```

Custom Hook
```python
from sceptre.hooks import Hook


class CustomHook(Hook):

    def __init__(self, *args, **kwargs):
        super(CustomHook, self).__init__(*args, **kwargs)

    def run(self):
        """
        run is the method called by Sceptre. It should carry out the work
        intended by this hook.

        self.argument is available from the base class and contains the
        argument defined in the Sceptre config file (see below)

        The following attributes may be available from the base class:
        self.stack_config  (A dict of data from <stack_name>.yaml)
        self.stack.stack_group_config  (A dict of data from config.yaml)
        self.connection_manager (A connection_manager)
        """
        print(self.argument)
```

Then install using `python setup.py install` or `pip install .` commands.

# Project Structure

In version 1 a work around to having cross-Environment dependencies was to have empty Stack files at the root of the Environment/StackGroup. With our improved handling of dependencies you no longer need these empty files. Further more having these empty files will result in Sceptre throwing an error as it will not find the required keys.



# CLI

The major changes that you are likely to encounter in `v2` are the changes to the
CLI.

## Usage:

`sceptre [OPTIONS] COMMAND [ARGS]...`

## Options:

- `--version`                - Show the version and exit.
- `--debug`                  - Turn on debug logging.
- `--dir`                    - TEXT - Specify sceptre directory.
- `--output`                 - [yaml|json]- The formatting style for command output.
- `--no-colour`              - Turn off output colouring.
- `--var`                    - TEXT - A variable to template into config files.
- `--var-file`               - FILENAME - A YAML file of variables to template into config files.
- `--ignore-dependencies`    - Ignore dependencies when executing command.
- `--help`                   - Show this message and exit.

## Commands:

- `create` - Creates a stack or a change set.
- `delete` - Deletes a stack or a change set.
- `describe` - Commands for describing attributes of stacks.
- `estimate-cost` - Estimates the cost of the template.
- `execute` - Executes a change set.
- `generate` - Prints the template.
- `new` - Commands for initialising Sceptre projects and stack groups.
- `launch` - Launch a stack or stack group.
- `list` - Commands for listing attributes of stacks.
- `set-policy` - Sets stack policy.
- `status` - Print status of stack or stack_group.
- `update` - Update a stack.
- `validate` - Validates the template.

You can pass either an individual Stack such as:

`sceptre launch prod/eu/network.yaml`

or you can pass a Stack Group such as:

`sceptre launch prod/eu`


## --ignore-dependencies

By default Sceptre 2.0 will attempt to resolve all dependencies when executing a command against a Stack. If you want to execute a command against a single Stack or Stack Group, without fully resolving dependencies you should use `--ignore-dependencies` flag. The `--ignore-dependencies` will prevent Sceptre from following implicit or explicit dependencies. This is especially useful if you want to use Change Sets in the same way you are used to in version 1. 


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

responses = plan.launch()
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
create or store a `StackGroup` object but it still respects cascading config etc.

### Stack

A `Stack` used to hold both the data and the functionality within the same class.
In `v2` a `Stack` is now a simple data class and the actions, such as `launch()`,
`delete()`, `update()` have been moved into `StackActions`