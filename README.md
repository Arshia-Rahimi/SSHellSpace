<img src="branding/logo.svg" width="88" height="88" alt="">

# SSHellSpace

A desktop SSH client for macOS, Windows, and Linux, built with Kotlin and Compose Multiplatform.

- Open SSH sessions and local shells in tabs.
- Browse and transfer remote files over SFTP.
- Organize connections, SSH keys, snippets, and known hosts in encrypted vaults. Import hosts from your OpenSSH config.
- Connect through jump hosts, use your SSH agent, and forward ports.

## Get started

Download SSHellSpace from [GitHub Releases](https://github.com/Arshia-Rahimi/SSHellSpace/releases).

To run from source, install JDK 17 or newer. The Gradle wrapper provisions the JDK 25 toolchain.

```sh
./gradlew run
```

On Windows, use `gradlew.bat run`.

## Screenshots

![Vault with saved SSH connections grouped by environment](docs/screenshots/vault.webp)

![Tabbed local terminal](docs/screenshots/terminal.webp)

![File browser showing a local project folder](docs/screenshots/files.webp)

## License

[GPL-3.0](LICENSE)
