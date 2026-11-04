# Set up gwu-hpc-mcp (instructions for agents)

A person asked you to set up gwu-hpc-mcp on their computer. It is a local MCP
server, with the short command name `ghm`, that lets agents use GW's Pegasus
cluster through an SSH connection the person authenticates themselves. Work
through these steps in order, and tell them what you are about to do before you
install or change anything.

## Rules

- **Only the person authenticates.** They run `ghm up` in their own terminal.
  Never ask for, guess, or handle a password or 2FA code, and never put one in
  chat or in a config file.
- Do not edit `~/.ssh/config`, disable host-key checking, or try another SSH route.
- Do not overwrite an existing ghm config (`ghm config init --force`) or remove
  other MCP servers from a client's config without asking.
- Do not run `ghm down` or kill SSH processes without asking. Other agents may be
  sharing the connection.

## 1. Check what is already there

Look for an installed `ghm` (`ghm --version`, or `~/.cargo/bin/ghm` directly), a
config at `~/.gwu-hpc-mcp/config.toml`, and an existing `gwu_hpc` entry in their
agent's MCP configuration. Reuse what works, and ask before replacing anything.

## 2. Ask the person

- Their **GW NetID**. It may differ from their computer username.
- Their **scratch directory**, such as `/scratch/YOUR_GROUP/YOUR_USER`. It must
  exist and be writable by them. Do not infer it from their username or group;
  if they do not know it, they should ask their lab or HPC administrator.
- **Which agent to register with**, if it is not the one you are running in.
- On Windows, whether they want a native install (the default) or WSL.

They also need a Pegasus account. If they do not have one, stop here and tell them.

## 3. Install

macOS, Linux, or WSL:

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download/gwu-hpc-mcp-installer.sh | sh
```

Windows PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/RileyLeff/gwu-hpc-mcp/releases/latest/download/gwu-hpc-mcp-installer.ps1 | iex"
```

The installer puts `ghm` and `gwu-hpc-mcp` in `~/.cargo/bin`
(`%USERPROFILE%\.cargo\bin` on Windows) and adds that folder to PATH for new
terminals. Your current shell may not see it yet, so call the binary by its full
path for the rest of this setup. To skip the shell profile or PATH edit, set
`GWU_HPC_MCP_NO_MODIFY_PATH=1`.

On Windows, have the person run `ghm down` and close any agent using ghm before
reinstalling; Windows cannot replace a running program. That may include you, so
ask first.

If the installer does not work on their machine, see the
[manual steps](https://raw.githubusercontent.com/RileyLeff/gwu-hpc-mcp/main/docs/install-binaries.md)
or build from source with the
[README's instructions](https://raw.githubusercontent.com/RileyLeff/gwu-hpc-mcp/main/README.md).

macOS and Linux also need an OpenSSH client (`ssh`). It ships with macOS. On
Linux, install the distribution's package if it is missing, for example
`openssh-client`. Windows does not need one, because ghm includes its own.

## 4. Create the config

Skip this if a config already exists and has the right scratch directory.

```sh
ghm config init --default-cwd '/scratch/YOUR_GROUP/YOUR_USER'
```

## 5. Have the person connect

Give them these instructions, with their real NetID filled in (and the full path
to `ghm` if a new terminal might not find it), and wait until they confirm they
are done:

1. If off campus, connect to [GW VPN](https://it.gwu.edu/vpn-global-protect) and
   stay connected.
2. In your own terminal, run `ghm up --user YOUR_NETID` and answer the prompts.
3. If SSH asks you to verify the host fingerprint, check it against GW's guidance.

Do not run `ghm up` for them.

## 6. Verify the connection

```sh
ghm status --user YOUR_NETID
ghm test --user YOUR_NETID
```

`status` should say `running`. `test` should exit successfully and print a Pegasus
hostname and the shared scratch root (`/scratch`); it does not check the person's
own scratch directory, which step 8 does. If it fails, run
`ghm doctor --user YOUR_NETID` and explain the result. If the connection is
missing, go back to step 5.

## 7. Register the MCP server

Use the commands for their client in the
[client setup guide](https://raw.githubusercontent.com/RileyLeff/gwu-hpc-mcp/main/docs/client-setup.md),
which covers Claude Code, Codex, native Windows, and WSL. Prefer user scope and
preserve existing entries. For other clients, use the JSON example under "Connect
your agent" in the
[README](https://raw.githubusercontent.com/RileyLeff/gwu-hpc-mcp/main/README.md).

## 8. Reload and confirm

Tell the person how to reload the MCP server in their client, or to restart the
client if needed. They do not need to run `ghm up` again. Reloading may end your
session, so before it happens, give them this to send to their agent:

> Call `health_check`, read `hpc_describe`, then run `hostname`, `id -un`, and
> `pwd` through `shell_exec` with a short timeout. Tell me whether they show my
> account and scratch directory.

MCP startup alone does not prove cluster access; these checks do. Setup is done
when they pass. Once the tools are available, follow the connection and Slurm
guidance that the server sends to agents.
