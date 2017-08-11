Sceptre's website is stored in the directory `docs/`. It is written in `Markdown`, and is rendered using [Jekyll](https://jekyllrb.com/). 

## Install

Before editing the website, `jekyll` must be installed (requires Ruby and Bundler to be installed):

```shell
$ cd docs
$ make install
```

The website can be served locally with:

```shell
$ make serve
```

## Making edits

To edit the website content, make changes to the relevant Markdown file. Top-level pages will be located at `docs/<name>.md`, and documentation pages are located at `docs/docs/<name>.md`.

### Alerts

Sceptre's website uses [Bootstrap](https://getbootstrap.com) for its `css`. Success, info, warning and danger alerts can be added using Bootstrap [alerts](https://getbootstrap.com/components/#alerts)

### Documenting templating

Jekyll uses a [templating language](https://jekyllrb.com/docs/templates/) internally. The delimiters for this language clash with the delimiters for the Jinja2 templating we use in Sceptre. When documenting Jinja2 functionality, you must wrap any content in `{% raw %}` and `{% endraw %}` tags.

e.g.

```
{% raw %}
{{ environment_variable.MY_VAR }}  # jinja templating
{% endraw %}
```

## Deploying changes

Changes to the Sceptre website are automatically deployed by our CI/CD pipeline. Open a pull request, and any changes will be deployed when the PR is merged.