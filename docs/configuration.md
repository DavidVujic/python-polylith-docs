# Configuration

The Polylith Workspace is configured using a __workspace.toml__ file at the root of the workspace.

A default configuration is created when running the `poly create workspace` command (see the [commands](commands.md) section).

> :material-information: As an alternative, you can put the configuration in the __top__ `pyproject.toml`.

Example of a workspace configuration:

``` toml
[tool.polylith]
namespace = "my_example_namespace"

[tool.polylith.structure]
theme = "loose"

[tool.polylith.tag.patterns]
stable = "stable-*"
release = "v[0-9]*"

[tool.polylith.resources]
brick_docs_enabled = false

[tool.polylith.test]
enabled = true
```


### Tags
Check for changes since a tag. Configure the tag pattern.

The preferred way of defining tag patterns is:
``` toml
[tool.polylith.tag.patterns]
stable = "stable-*"
release = "v[0-9]*"
```

By default, Polylith uses the `-committerdate` when fetching tags with the underlying `git` command.
The sorting might be incorrect when using _annotated tags_. To solve this, you can configure
the sorting.

Example, setting a different sorting option than the default:
``` toml
[tool.polylith.tag]
sorting = ["-creatordate"]
```

### Components and bases documentation
When `brick_docs_enabeld = true`, a README is added when creating a component or a base.

### Testing
The create component and brick [commands](commands.md) will also create corresponding unit tests when `enabled = true` in the test section of the workspace configuration.


### Custom command output path
The `poly info`, `poly deps` and `poly libs` commands have support for a `--save` option.
By default, the command output will be saved to `development/poly/<the command>.txt`.
But you can configure it, if you want to store the output in a different location.

Example configuration:

``` toml
[tool.polylith.commands]
output = "somewhere/else"
```

Or, configure output location by command:

``` toml
[tool.polylith.commands.deps]
output = "somewhere/else"
```

### Project name alias
This is useful for Monorepos with many and/or very long project names. Using an alias for a project name can improve the visualization when running the poly commands (such as `poly info`). If there is an alias configured, it will be used in the tables instead of the project name.

Configure it in the root-level __workspace.toml__ (or if you prefer the root-level _pyproject.toml_):

``` toml
[tool.polylith.projects.alias]
my-api-project-name-with-a-long-name = "api"
my-kafka-handler-project-service = "kafka-handler"
```

### Project groups
This is useful for teams using Domain Driven Design practices, such as _bounded contexts_, or have project types to separate individual projects in a Monorepo. In the Polylith context, the grouping of projects can now be used to filter out the `poly info` view by group(s).

This command will display the Workspace information, but will filter out the brick-project matrix in `poly info`  to only show the projects in the selected group(s). You can add one or several groups to the command option.

``` toml
[tool.polylith.projects.groups]
purchase = ["project-a", "project-c"]
order = ["the-order-project", "project-x"]
```

### Team ownership
A common question about Monorepos and Polylith in specific is:
> "What about Team ownership?"

Team Ownership within Software Development in general shouldn't be about the _lines of code_. Ownership should be about the thing being deployed (the service, the app or command line tool).
Even with a multi-repo microservices setup, there are usually shared libraries without any dedicated owner.

In Polylith, __all code is shared__. It doesn't make much sense if one team owns a set of bricks and another team owns a different part of the code in a Monorepo.
But, it makes sense to have ownership of _projects_. It is possible to configure ownership of a project (the name or the alias) or an entire group.

``` toml
[tool.polylith.projects.teams]
the-core-team = ["project-a"]
the-api-team = ["project-x"]

# or an entire group
the-api-team = ["purchase"]
```

The output can be used to send automated notifications to the teams in _Slack_, _Teams_ or any of your favorite communication tool. It can be used to automate the requested reviewers for a Pull Request. For _GitHub_, you can add an action that sets the reviewers based on the teams.

``` shell
poly diff --teams --short
```
