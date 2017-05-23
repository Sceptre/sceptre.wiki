# Website

**Note: Sceptre's website is in a transitional stage. This documentation refers to the new website.**

Sceptre's website is stored in the directory `website/`. It is written in `Markdown`, and is rendered using [Jekyll](https://jekyllrb.com/). 

## Install

Before editing the website, `jekyll` must be installed (requires Ruby and Bundler to be installed):

```shell
$ cd website
$ make install
```

The website can be served locally with:

```shell
$ make serve
```

## Making edits

To edit the website content, make changes to the relevant Markdown file. Top-level pages will be located at `website/<name>.md`, and documentation pages are located at `website/docs/<name>.md`.

### Alerts

Sceptre's website uses [Bootstrap](https://getbootstrap.com) for its `css`. Success, info, warning and danger alerts can be added using Bootstrap [alerts](https://getbootstrap.com/components/#alerts)

## Deploying changes

Changes to the Sceptre website are automatically deployed by our CI/CD pipeline. Open a pull request, and any changes will be deployed when the PR is merged.