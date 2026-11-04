# Install prebuilt binaries

Each tagged release ships prebuilt `ghm` and `gwu-hpc-mcp` binaries, so you do
not need Rust or Xcode's command-line tools to install them. Releases are built
by [dist](https://github.com/axodotdev/cargo-dist) in GitHub Actions; see
[Cutting a release](#cutting-a-release).

## Install with the installer

macOS, Linux, or WSL:

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download/gwu-hpc-mcp-installer.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download/gwu-hpc-mcp-installer.ps1 | iex"
```

The installer puts both binaries in `~/.cargo/bin` (`%USERPROFILE%\.cargo\bin` on
Windows, or `$CARGO_HOME/bin` if you set `CARGO_HOME`) and adds that folder to your
PATH. Open a new terminal afterwards so the change takes effect, then run
`ghm --version` to confirm which binary is on your PATH.

- If you previously installed with `cargo install`, the installer replaces that
  copy in place.
- Set `GWU_HPC_MCP_NO_MODIFY_PATH=1` to skip editing your shell profile (or, on
  Windows, your user PATH).
- On Windows, run `ghm down` and close your agent before reinstalling; Windows
  cannot replace a running `.exe`.
- To pin a version, replace `latest/download` in the URL with `download/v1.2.3`,
  using a tag from the
  [releases page](https://github.com/RileyLeff/gwu-hpc-mcp/releases).

After installing, continue with the
[first connection guide](../README.md#first-connection-from-config-to-ghm-up).

## What a release contains

| Platform | Archive | Status |
| --- | --- | --- |
| macOS, Apple silicon | `gwu-hpc-mcp-aarch64-apple-darwin.tar.xz` | Supported |
| macOS, Intel | `gwu-hpc-mcp-x86_64-apple-darwin.tar.xz` | Supported |
| Linux / WSL, x86_64 | `gwu-hpc-mcp-x86_64-unknown-linux-musl.tar.xz` | Supported |
| Linux / WSL, ARM64 | `gwu-hpc-mcp-aarch64-unknown-linux-musl.tar.xz` | Supported |
| Windows, x86_64 and ARM64 | `gwu-hpc-mcp-x86_64-pc-windows-msvc.zip` | Supported |

The Linux builds are statically linked against musl, so one binary runs on any
distribution and inside WSL with no glibc version requirements.

Each archive has a matching `.sha256` file, and `sha256.sum` lists all of
them. The release also includes `gwu-hpc-mcp-installer.sh` (macOS, Linux, WSL)
and `gwu-hpc-mcp-installer.ps1` (Windows).

Not sure which archive you need? Run `uname -sm`:

- `Darwin arm64` → `aarch64-apple-darwin`
- `Darwin x86_64` → `x86_64-apple-darwin`
- `Linux x86_64` → `x86_64-unknown-linux-musl`
- `Linux aarch64` → `aarch64-unknown-linux-musl`

On Windows, use the `x86_64-pc-windows-msvc` build. It runs natively with
ghm's built-in SSH client, so it needs neither WSL nor OpenSSH, and Windows on
ARM runs it through its built-in x64 emulation. If you prefer WSL, install the
Linux build inside WSL instead; the two installations do not share a
connection.

## Install one archive by hand

To check the download yourself instead of running the installer, replace `TARGET`
with your platform from the table above:

```sh
TARGET=aarch64-apple-darwin
BASE=https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download
mkdir -p ~/ghm-download && cd ~/ghm-download
curl --proto '=https' --tlsv1.2 -LfO "$BASE/gwu-hpc-mcp-$TARGET.tar.xz"
curl --proto '=https' --tlsv1.2 -LfO "$BASE/gwu-hpc-mcp-$TARGET.tar.xz.sha256"
shasum -a 256 -c "gwu-hpc-mcp-$TARGET.tar.xz.sha256"   # Linux/WSL: sha256sum -c
tar -xJf "gwu-hpc-mcp-$TARGET.tar.xz"
mkdir -p ~/.cargo/bin
mv "gwu-hpc-mcp-$TARGET/ghm" "gwu-hpc-mcp-$TARGET/gwu-hpc-mcp" ~/.cargo/bin/
```

The checksum line should end in `OK`. On macOS, `shasum` may also print
`1 line is improperly formatted`; that is a trailing blank line in the
checksum file and is harmless. Make sure `~/.cargo/bin` is on your PATH. The
MCP registration commands in [client-setup.md](client-setup.md) reference
`$HOME/.cargo/bin/ghm`; if you install elsewhere, use that path instead.

On Windows, in PowerShell:

```powershell
$zip = 'gwu-hpc-mcp-x86_64-pc-windows-msvc.zip'
$base = 'https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download'
New-Item -ItemType Directory -Force "$HOME\ghm-download" | Out-Null
Set-Location "$HOME\ghm-download"
Invoke-WebRequest "$base/$zip" -OutFile $zip
Invoke-WebRequest "$base/$zip.sha256" -OutFile "$zip.sha256"
$expected = (Get-Content "$zip.sha256").Split(' ')[0]
if ((Get-FileHash $zip).Hash -ne $expected) { throw 'checksum mismatch' }
Expand-Archive -Force $zip extracted
$bin = "$HOME\.cargo\bin"
New-Item -ItemType Directory -Force $bin | Out-Null
Move-Item -Force extracted\*.exe $bin
$path = [Environment]::GetEnvironmentVariable('Path', 'User')
if (($path -split ';') -notcontains $bin) {
  [Environment]::SetEnvironmentVariable('Path', "$path;$bin", 'User')
}
```

This checks the archive, installs both `.exe` files in `%USERPROFILE%\.cargo\bin`,
and adds that folder to your user PATH. Open a new terminal afterwards.

## macOS Gatekeeper

The macOS binaries are not signed with an Apple Developer ID or notarized.
Whether Gatekeeper objects depends on how you download them:

- **Terminal downloads are fine.** `curl` and `tar` in Terminal do not add the
  quarantine attribute, so the binaries run without a prompt.
- **Browser downloads are blocked.** Safari and Chrome mark downloads as
  quarantined, and macOS then refuses to run `ghm` ("Apple could not verify
  ..."). Clear the attribute after extracting:

  ```sh
  xattr -d com.apple.quarantine ~/.cargo/bin/ghm ~/.cargo/bin/gwu-hpc-mcp
  ```

Removing the need for that step requires notarization, which needs a paid
Apple Developer account. dist can codesign macOS binaries with a Developer ID
certificate (the `macos-sign` setting), but it does not notarize yet, so that
would take a custom `notarytool` step in the release workflow.

## Windows SmartScreen and signing

The Windows build is unsigned. Unsigned `.exe` files
downloaded with a browser trigger SmartScreen ("Windows protected your PC");
users must choose **More info → Run anyway**. The PowerShell installer
downloads with `irm`, which does not mark files as downloaded from the
internet, so it does not trigger SmartScreen.

The planned signing path is
[Azure Artifact Signing](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart)
(formerly Trusted Signing), which dist 0.33 supports directly. Signing signs
the `.exe` files and the PowerShell installer during the release. Check
Microsoft's current eligibility and pricing first. To enable it:

1. Create an Artifact Signing account, complete identity validation, and
   create a Public Trust certificate profile.
2. Create an Azure app registration with a GitHub OIDC federated credential
   for `repo:RileyLeff/gwu-hpc-mcp:environment:release`, and give it the
   *Artifact Signing Certificate Profile Signer* role.
3. Add `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, and `AZURE_SUBSCRIPTION_ID` as
   repository secrets.
4. Add to `dist-workspace.toml`, then run `dist init`:

   ```toml
   [dist.azure-windows-sign]
   endpoint = "https://REGION.codesigning.azure.net/"
   account-name = "YOUR_SIGNING_ACCOUNT"
   certificate-profile-name = "YOUR_CERTIFICATE_PROFILE"
   ```

Until then, prefer the PowerShell installer over a browser download.

## Cutting a release

Release configuration lives in `dist-workspace.toml`; the workflow in
`.github/workflows/release.yml` is generated from it. After editing the config,
run `dist init` (or `dist generate`) to regenerate the workflow rather than
editing it by hand. Install dist with `brew install cargo-dist` or from its
[releases](https://github.com/axodotdev/cargo-dist/releases).

1. Bump `version` in `Cargo.toml` and commit.
2. Check locally:

   ```sh
   dist plan
   dist build --artifacts=all --target aarch64-apple-darwin
   ```

   Pass your own host's target. Without `--target`, dist tries every
   platform and needs `cargo-zigbuild` and `cargo-xwin` to cross-compile.
   Output lands in `target/distrib/`.

3. Tag and push. The tag must be `v` plus the `Cargo.toml` version (shown here
   for 1.2.3):

   ```sh
   git tag v1.2.3
   git push upstream v1.2.3
   ```

The workflow builds every target, then creates a GitHub Release with the
archives, checksums, and installers. A version with a suffix such as
`v0.2.0-rc.1` is published as a prerelease. Pull requests run only `dist plan`.

### Homebrew (not enabled)

`dist-workspace.toml` contains a commented-out Homebrew tap configuration.
Enabling it needs a public tap repository (for example
`RileyLeff/homebrew-tap`) and a `HOMEBREW_TAP_TOKEN` secret with write access to
it. Then users could run `brew install RileyLeff/tap/gwu-hpc-mcp`.
