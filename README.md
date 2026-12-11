# gh repo-size

[GitHub-CLI][gh] extension to query the size of select GitHub repository.
Yeah, as simple as that.
Currently, submodule is not counted.

PS: Due to GitHub server storing codes as bare git repo,
reported size is larger than packed tarball
and smaller than actual disk size after `git clone`, this is expected.

## Prerequisites

Nushell

## Quickstart

```sh
# Install
gh ext install Vinfall/gh-repo-size --pin nushell

# Usage, accepted styles
gh repo-size Vinfall/gh-repo-size
gh repo-size github.com/torvalds/linux
gh repo-size https://github.com/torvalds/linux
# Also possible to use bare API
gh repo-size -r torvalds/linux
gh repo-size --raw torvalds/linux

# Uninstall
gh ext remove Vinfall/gh-repo-size
```

## [License](COPYING)

Licensed under CC0 1.0 Universal or Public Domain, whichever is more permissive.

[gh]: https://github.com/cli/cli
