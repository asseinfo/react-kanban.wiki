# How to publish the lib to NPM?

The project is setup to deploy automatically as soon as both the `main` branch pass on CI and the semantic-release detects a new version.

You can check this automation [here](https://github.com/asseinfo/react-kanban/blob/9e0c9c8fab15fbc6efbea866f187af83f3d0a7e8/.github/workflows/test.yml#L50-L56) and [here](https://github.com/asseinfo/react-kanban/blob/9e0c9c8fab15fbc6efbea866f187af83f3d0a7e8/.github/workflows/release.yml#L19-L23).

## Publishing manually

### Requirements

- **`write` authorization in this the repo**

- **NPM Token**

[You'll need a NPM token](https://www.npmjs.com/settings/lourenci/tokens). This token needs the `publish` authorization.

Make sure your account **doesn't require 2FA** to publish packages, once semantic-release doesn't authenticate through 2FA.

- **GitHub token**

You'll need a [GitHub's PAT](https://github.com/settings/tokens/new?scopes=public_repo) token with `public-repo` authorization.

### Publish with
```bash
GITHUB_TOKEN=token NPM_TOKEN=token yarn semantic-release --ci false -r git@github.com:asseinfo/react-kanban.git -b main
```