<div align="center">
    <h1>Radon</h1>
    <p>
        A free and open-source browser, forked from
        <a href="https://github.com/imputnet/helium">Helium</a>.
    </p>
</div>

> [!NOTE]
> Radon is in early development. There are no releases yet.

Radon keeps Helium's Chromium architecture, privacy foundations, ad blocking
and features, and adds its own identity and selected improvements.
See [NOTICE.md](NOTICE.md) for attribution and what is still shared with Helium.

## Repository layout
This repository is Radon's patch set and tooling. It is not a Chromium tree:
a build downloads Chromium, applies `patches/` (listed in `patches/series`) and
copies in `chromium/`, `resources/` and `i18n/`. Platform packaging lives in
separate repositories; for Windows, see the Radon Windows packaging repo, which
includes this repo as a submodule.

## Development
Upstream development docs for the shared build system:
[Helium macOS building guide](https://github.com/imputnet/helium-macos/blob/main/docs/building.md#development-build-and-environment).
Windows instructions are in the Windows packaging repo's README.

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md).

## Credits

### Helium
Radon is a fork of [Helium](https://github.com/imputnet/helium), created by
the Helium Authors and licensed under GPL-3.0. Most of what Radon does is
Helium's work, and its git history is preserved in this repository.

### The Chromium project
[The Chromium Project](https://www.chromium.org/) is at the core of Helium,
making it possible in the first place.

### ungoogled-chromium
Helium originally branched off
[ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium).
Special thanks to everyone behind ungoogled-chromium, they made working with
Chromium much easier.

### Other Chromium projects

Helium includes some patches from other open source Chromium projects:

- [Inox patchset](https://github.com/gcarq/inox-patchset)
- [Debian](https://tracker.debian.org/pkg/chromium-browser)
- [Bromite](https://github.com/bromite/bromite)
- [Iridium Browser](https://iridiumbrowser.de/)
- [Brave](https://github.com/brave/brave-core)

All patches are sorted by vendor in the [patches](patches/) directory of this repo.

## License
All code, patches, modified portions of imported code or patches, and
any other content that is unique to Helium and not imported from other
repositories is licensed under GPL-3.0. See [LICENSE](LICENSE).

Any content imported from other projects retains its original license (for
example, any original unmodified code imported from ungoogled-chromium remains
licensed under their [BSD 3-Clause license](LICENSE.ungoogled_chromium)).
