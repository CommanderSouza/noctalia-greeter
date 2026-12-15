# Noctalia Greeter

> **This is a fork** of [noctalia-dev/noctalia-greeter](https://github.com/noctalia-dev/noctalia-greeter)
> v1.7.3 (branch `noctalia`). It adds settings that make the login screen look like
> Noctalia's lock screen:
>
> - `[appearance] panel_opacity` (0.0 to 1.0, default 1.0) fades the login panel's background
>   and border while the fields, buttons and avatar stay opaque.
> - `[session] hide_selector = true` hides the session picker; the default or last session
>   is used.
> - `[login_box] layout = "compact"` replaces the panel at the password step with the lock
>   screen's compact login box: only the password field and a check button, placed and styled
>   like the lock screen widget (`x`, `y`, `width`, `input_opacity`, `input_radius`,
>   `center_password_text`), optionally with the user's avatar and real name above it
>   (`show_user`, `avatar_size`, `avatar_radius`). See [Compact login box](docs/user/configuration.md#compact-login-box).
>
> It ships as the Arch package `noctalia-greeter-fork` (`packaging/arch`), which replaces
> `noctalia-greeter`.

A minimal login greeter for [greetd](https://github.com/kennylevinsen/greetd) that matches the look and feel of [Noctalia Shell](https://github.com/noctalia-dev/noctalia-shell).

<p><br/></p>

<p align="center">
  <img src="https://assets.noctalia.dev/noctalia-logo.svg?v=2" alt="Noctalia Logo" style="width: 192px" />
</p>

<p><br/></p>

<p align="center">
  <a href="https://github.com/noctalia-dev/noctalia-greeter/commits">
    <img src="https://img.shields.io/github/last-commit/noctalia-dev/noctalia-greeter?style=for-the-badge&labelColor=0C0D11&color=A8AEFF&logo=git&logoColor=FFFFFF&label=commit" alt="Last commit" />
  </a>
  <a href="https://github.com/noctalia-dev/noctalia-greeter/stargazers">
    <img src="https://img.shields.io/github/stars/noctalia-dev/noctalia-greeter?style=for-the-badge&labelColor=0C0D11&color=A8AEFF&logo=github&logoColor=FFFFFF" alt="GitHub stars" />
  </a>
  <a href="https://docs.noctalia.dev">
    <img src="https://img.shields.io/badge/docs-A8AEFF?style=for-the-badge&logo=gitbook&logoColor=FFFFFF&labelColor=0C0D11" alt="Documentation" />
  </a>
  <a href="https://discord.noctalia.dev">
    <img src="https://img.shields.io/badge/discord-A8AEFF?style=for-the-badge&labelColor=0C0D11&logo=discord&logoColor=FFFFFF" alt="Discord" />
  </a>
</p>

## What is Noctalia Greeter?

Noctalia Greeter is the screen you see before your desktop session starts. It lets you pick a user, enter your password, choose a Wayland session, and pick a color scheme - with the same visual language as Noctalia. A [configurable clock](docs/user/configuration.md#clock) uses Noctalia-compatible time/date formats, separate time and date font sizes, and the active greeter palette.

The default date format matches Noctalia (`%A, %x`). When no time locale is inherited, the greeter reads the system locale configuration, then falls back to an installed English locale. See [Clock](docs/user/configuration.md#clock) for locale precedence and overrides.

Long session and color scheme menus fit within the screen and show a scrollbar.
Use the mouse wheel, drag the scrollbar, or navigate with the arrow keys; see
[keyboard and cursor controls](docs/user/input.md#keyboard-controls).

It is built for **greetd**: greetd launches `noctalia-greeter-session`, which starts the bundled wlroots compositor and runs the greeter inside that session.

Pair it with **[Noctalia v5](https://github.com/noctalia-dev/noctalia)** if you want wallpaper and palette synced from the shell settings (optional).

## Get started

Follow the **[installation guide](docs/user/installation.md)** for distribution
packages, NixOS, greetd configuration, and a safe handoff from another display
manager. If no package is available, use the separate
**[source-build guide](docs/user/building-from-source.md)**, then return to the
main installation flow.

On Arch Linux, install `noctalia-greeter` from Extra or `noctalia-greeter-git`
from the AUR.

After installation:

- [Configure the greeter](docs/user/configuration.md)
- [Set up optional Sync with Noctalia](docs/user/sync.md)
- [Troubleshoot a login or display problem](docs/user/troubleshooting.md)

Administrator settings in `greeter.toml` survive startup migration, appearance
Sync, and login-screen choices unchanged. Mutable state lives in `sync.toml`.

Configure mouse speed and acceleration under `[pointer]`; see
[Pointer sensitivity](docs/user/input.md#pointer-sensitivity).

Account switching and login cancellation are shared across monitors; see
[Keyboard controls](docs/user/input.md#keyboard-controls).

## Scope

Noctalia Greeter is a **display/login greeter** for greetd. It handles user/session selection and authentication UI.

It is **not** a desktop shell or compositor replacement.

---

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for contributor guidance.

See [MAINTAINERS.md](MAINTAINERS.md) for trusted release signers and the signature policy.

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

Bundled Wuffs code is available under Apache-2.0 or MIT. See
[packaging notes](PACKAGING.md#vendored-no-system-package) for its license notices.

## Star History

<p align="center">
  <a href="https://github.com/noctalia-dev/noctalia/stargazers">
    <img src="https://api.noctalia.dev/stars-animated/greeter" alt="Star History" />
  </a>
</p>

## Credits

Thanks to these open source projects:

- [Noctalia Greeter](https://github.com/noctalia-dev/noctalia-greeter) (MIT): the whole greeter; this fork only adds the lock screen look settings.
- [Arch Linux noctalia-greeter package](https://gitlab.archlinux.org/archlinux/packaging/packages/noctalia-greeter) (0BSD): the base of `packaging/arch/PKGBUILD`.
