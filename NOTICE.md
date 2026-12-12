# Notice

Radon is a fork of [Helium](https://github.com/imputnet/helium)
(Copyright The Helium Authors, GPL-3.0), which is itself based on
[ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium)
(BSD-3-Clause, see [LICENSE.ungoogled_chromium](LICENSE.ungoogled_chromium)) and
[Chromium](https://www.chromium.org/) (Copyright The Chromium Authors).

- Original copyright headers in source files (including "The Helium Authors")
  are intentionally preserved. Radon's own changes are GPL-3.0, see [LICENSE](LICENSE).
- Patches from other projects keep their original licenses; they are sorted by
  origin under `patches/` (Brave, Bromite, Debian, Inox, Iridium, ungoogled-chromium).
- "Helium" and its logo belong to their owners and are not used as Radon's
  name or icon.

## Still provided by Helium

Radon currently depends on infrastructure operated by the Helium project:
Helium services (`services.helium.imput.net`: extension proxy, bangs, filter
lists, spellcheck), the component server, the push server, and the
`helium-onboarding`, `uBlock` fork and `helium-nonfree-assets` downloads listed
in `deps.ini`. Radon uses these under their own terms until replacements exist.
Browser auto-update is disabled, because Helium's update feed would replace
Radon with Helium.
