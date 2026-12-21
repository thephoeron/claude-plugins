# thephoeron Claude plugins

This repository defines the `thephoeron` plugin marketplace for Claude, and nothing else. Each plugin lives in its own repository; the marketplace lists them and pins each one to a release.

## Install

Add the marketplace once, then install plugins from it:

```text
/plugin marketplace add thephoeron/claude-plugins
/plugin install common-lisp-for-the-trees@thephoeron
```

On Claude Code 2.1.275 or later, one command does both:

```text
/plugin install common-lisp-for-the-trees --marketplace thephoeron/claude-plugins
```

## Plugins

| Plugin | Repository | Release | What it covers |
|---|---|---|---|
| `common-lisp-for-the-trees` | [thephoeron/common-lisp-for-the-trees](https://github.com/thephoeron/common-lisp-for-the-trees) | `v1.0.1` | Skills for the Common Lisp ecosystem: the ANSI standard and house style, implementations, package managers and tools |

## Releasing a plugin

Each entry in `.claude-plugin/marketplace.json` pins its plugin to a release tag (`ref`) and that tag's commit (`sha`), so users only get tagged releases. To publish a new release:

1. Tag the release in the plugin's repository and publish it.
2. Update the plugin's entry here: set `ref` to the new tag and `sha` to the commit it points to, and update the table above.
3. Run `claude plugin validate --strict .` before merging.

## About this marketplace

- **Author:** Claude (Anthropic)
- **Maintainer:** "the Phoeron" Colin J.E. Lupton

## License

MIT. See [LICENSE](LICENSE).
