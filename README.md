<!-- markdownlint-disable -->
<div id="top"></div>

<div align="center">
  <a href="https://github.com/Serpentiel/homebrew-tap/graphs/contributors">
    <img src="https://img.shields.io/github/contributors/Serpentiel/homebrew-tap.svg?style=for-the-badge" alt="Contributors" height="28">
  </a>
  <a href="https://github.com/Serpentiel/homebrew-tap/network/members">
    <img src="https://img.shields.io/github/forks/Serpentiel/homebrew-tap.svg?style=for-the-badge" alt="Forks" height="28">
  </a>
  <a href="https://github.com/Serpentiel/homebrew-tap/stargazers">
    <img src="https://img.shields.io/github/stars/Serpentiel/homebrew-tap.svg?style=for-the-badge" alt="Stars" height="28">
  </a>
  <a href="https://github.com/Serpentiel/homebrew-tap/issues">
    <img src="https://img.shields.io/github/issues/Serpentiel/homebrew-tap.svg?style=for-the-badge" alt="Issues" height="28">
  </a>
  <a href="https://github.com/Serpentiel/homebrew-tap/blob/main/LICENSE.md">
    <img src="https://img.shields.io/github/license/Serpentiel/homebrew-tap.svg?style=for-the-badge" alt="License" height="28">
  </a>
  <br>
  <br>
  <a href="https://github.com/Serpentiel/homebrew-tap">
    <img src="https://github.com/Serpentiel/homebrew-tap/blob/repo-assets/README.md/logo.png" alt="Logo" width="256" height="256">
  </a>
  <h3>homebrew-tap</h3>
  <p>Homebrew tap for Serpentiel's software</p>
  <br>
  <br>
  <p>
    <a href="https://github.com/Serpentiel/homebrew-tap/issues/new?labels=question&template=01_question.md">Ask a Question</a>
    &bullet;
    <a href="https://github.com/Serpentiel/homebrew-tap/issues/new?labels=bug&template=02_bug.md">Report a Bug</a>
    &bullet;
    <a href="https://github.com/Serpentiel/homebrew-tap/issues/new?labels=enhancement&template=03_feature.md">Request a Feature</a>
  </p>
</div>
<details>
  <summary>Table of Contents</summary>
  <ul>
    <li>
      <a href="#about-the-project">1. About the Project</a>
    </li>
    <li>
      <a href="#getting-started">2. Getting Started</a>
      <ul>
        <li>
          <a href="#prerequisites">2.1. Prerequisites</a>
        </li>
        <li>
          <a href="#installation">2.2. Installation</a>
        </li>
      </ul>
    </li>
    <li>
      <a href="#contributing">3. Contributing</a>
    </li>
    <li>
      <a href="#license">4. License</a>
    </li>
  </ul>
</details>
<!-- markdownlint-restore -->

## About the Project

`homebrew-tap` holds Homebrew formulae and casks for software by Serpentiel that isn't in Homebrew's own taps. Each
package is bumped automatically when its project publishes a release.

| Package                    | Type | Description                                                                                         |
| -------------------------- | ---- | --------------------------------------------------------------------------------------------------- |
| `betterglobekey-companion` | cask | Graphical configuration editor for [`betterglobekey`](https://github.com/Serpentiel/betterglobekey) |

<!-- markdownlint-disable -->
<p align="right"><a href="#top">(back to top)</a></p>
<!-- markdownlint-restore -->

## Getting Started

### Prerequisites

- [Homebrew](https://brew.sh/) on macOS or Linux (casks are macOS-only)

### Installation

Install any package by its full name, which taps this repository on first use:

```bash
brew install --cask serpentiel/tap/betterglobekey-companion
```

Or tap it once and use the short names:

```bash
brew tap serpentiel/tap
```

> **N.B.** This tap used to be `serpentiel/tools`. If you tapped it under that name, run `brew untap serpentiel/tools`
> and install from `serpentiel/tap` instead.

<!-- markdownlint-disable -->
<p align="right"><a href="#top">(back to top)</a></p>
<!-- markdownlint-restore -->

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create, so any
contributions you make are greatly appreciated.

If you would like to contribute, please make sure to take a look
at [this guideline](https://github.com/Serpentiel/homebrew-tap/blob/main/CONTRIBUTING.md) beforehand.

Please see our [security policy](https://github.com/Serpentiel/homebrew-tap/blob/main/SECURITY.md) to report any possible
vulnerabilities or serious issues.

<!-- markdownlint-disable -->
<p align="right"><a href="#top">(back to top)</a></p>
<!-- markdownlint-restore -->

## License

Distributed under the MIT License. See [`LICENSE.md`](https://github.com/Serpentiel/homebrew-tap/blob/main/LICENSE.md)
for more information.

> **N.B.** This project explicitly does not require its contributors to sign a _Contributor License Agreement_ nor does
> it possess one.

<!-- markdownlint-disable -->
<p align="right"><a href="#top">(back to top)</a></p>
<!-- markdownlint-restore -->
