# nix init action

[![check](https://trev.zip/llc/nix-init/actions/workflows/check.yaml/badge.svg?branch=main&logo=forgejo&logoColor=%23bac2de&label=check&labelColor=%23313244)](https://trev.zip/llc/nix-init/actions?workflow=check.yaml)
[![vulnerable](https://trev.zip/llc/nix-init/actions/workflows/vulnerable.yaml/badge.svg?branch=main&logo=forgejo&logoColor=%23bac2de&label=vulnerable&labelColor=%23313244)](https://trev.zip/llc/nix-init/actions?workflow=vulnerable.yaml)

composite action to initialize nix-based repos. Got tired of writing basically the same few steps for every job so this does all the important stuff in one:

- create a github app token ([`actions/create-github-app-token`](https://github.com/actions/create-github-app-token)) (optional)
- checkout the repository ([`actions/checkout`](https://github.com/actions/checkout))
- setup git user for pushing changes
- setup optimal nix environment ([`wimpysworld/nothing-but-nix`](https://github.com/wimpysworld/nothing-but-nix))
- install nix ([`NixOS/nix-installer-action`](https://github.com/NixOS/nix-installer-action)) with `ca-derivations`, `dynamic-derivations` and `recursive-nix` enabled, unless nix is already installed
- set nix config equal to `nixConfig` in flake (if there is one)
- on linux, limit nix's `cores` and `max-jobs` to the CPUs the job may use, so a runner pinned to a few of the machine's CPUs doesn't start a build process per machine CPU
- setup caching ([`Mic92/niks3-action`](https://github.com/Mic92/niks3-action)) (optional)
- use environment from flake (optional)
- add packages from flakes to `PATH` (optional)

it usually runs in < 1 minute, and works with self-hosted/gitea/forgejo action runners.

## Usage

### Forgejo

```yaml
- name: Initialize
  uses: llc/nix-init@v1.89.0
```

### GitHub

```yaml
- name: Initialize
  uses: spotdemo4/nix-init@v1.89.0
```

### Without a flake

a `flake.nix` isn't required. without one, everything works except [`shell`](#shell), and the steps that read the flake are skipped:

- `nixConfig` isn't applied, so set nix options with [`config`](#github_token-config) instead
- `NIX_PATH` isn't set, since it points `nixpkgs` at the one locked in `flake.lock`
- flake references in [`packages`](#packages) and [`niks3_bin`](#niks3_bin), such as `nixpkgs#jq`, resolve through the global flake registry, so they aren't pinned and can change between runs. to pin them, use a locked reference such as `github:NixOS/nixpkgs/<rev>#jq`

## Inputs

### `app_id`, `app_key`

options for [`actions/create-github-app-token`](https://github.com/actions/create-github-app-token)

### `token`, `ref`, `fetch_depth`, `submodules`, `path`

options for [`actions/checkout`](https://github.com/actions/checkout)

### `github_token`, `config`

options for [`NixOS/nix-installer-action`](https://github.com/NixOS/nix-installer-action)

setting `cores` or `max-jobs` in `config` replaces the CPU count the action sets on linux

when nix is already installed, for example in a runner image, the installer is skipped, and `config` and `github_token` are added to the nix config for the rest of the job instead. the token is added with `extra-access-tokens`, so a github.com token the installation already has takes precedence. the installed nix should be configured like the installer configures it, with flakes enabled and the job's user trusted

### `niks3_url`

server url for [`Mic92/niks3-action`](https://github.com/Mic92/niks3-action) to use a [niks3](https://github.com/Mic92/niks3) cache

### `niks3_bin`

niks3 binary for [`Mic92/niks3-action`](https://github.com/Mic92/niks3-action) to use instead of downloading it. `niks3-hook` must be in the same directory. when unset, a `niks3` already on `PATH` with `niks3-hook` beside it is used, for example in a runner image, and otherwise niks3 is downloaded. either a path, or a flake installable that is built with nix, where flake inputs such as `nixpkgs` resolve to the ones locked in your `flake.lock`, or through the flake registry [without a flake](#without-a-flake). an installable is downloaded from the niks3 cache when the cache has it, so it's only built when nothing has pushed it there yet

```yaml
- name: Initialize
  uses: llc/nix-init@v1.89.0
  with:
    niks3_bin: nixpkgs#niks3
```

### `shell`

development shell to load from a flake. requires a `flake.nix`

```nix
# flake.nix
devShells.x86_64-linux.ci = pkgs.mkShell {
    packages = with pkgs; [
        flake-checker
    ];
};
```

```yaml
- name: Initialize
  uses: llc/nix-init@v1.89.0
  with:
    shell: ci

- name: Check flake
  run: flake-checker -f
```

### `packages`

flake installables to add to `PATH`, like `nix shell`, as an alternative to a development shell. separate them with newlines or spaces. they are built with nix, and flake inputs such as `nixpkgs` resolve to the ones locked in your `flake.lock`, or through the flake registry [without a flake](#without-a-flake)

```yaml
- name: Initialize
  uses: llc/nix-init@v1.89.0
  with:
    packages: |
      nixpkgs#flake-checker
      nixpkgs#jq

- name: Check flake
  run: flake-checker -f
```

## Outputs

### `platform`

git platform (`github`/`gitea`/`forgejo`)

### `os`

runner operating system (`linux`/`darwin`/`windows`)

### `arch`

runner architecture (`amd64`/`arm64`/`arm`/`386`)

### `token`

token created by [`actions/create-github-app-token`](https://github.com/actions/create-github-app-token)

### `name`

the username from the token, used for git operations

### `email`

the email from the token, used for git operations

### `system`

the nix system platform (eg. `x86_64-linux`)

### `version`

the nix version

## Contributing

see [CONTRIBUTING.md](CONTRIBUTING.md) for requirements and getting started
