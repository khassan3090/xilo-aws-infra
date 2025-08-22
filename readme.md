# infrastructure

This repository defines the xilo infrastructure developed
with [Cloud Posse](https://cloudposse.com/) in 2H22.


Key components:

* [Terraform](https://www.terraform.io/) [Infrastructure as Code](https://en.wikipedia.org/wiki/Infrastructure_as_code) recipes/templates
* [Atmos](https://atmos.tools/) a tool for authoring and wrangling Terraform at scale
* [Kubernetes (k8s)](https://kubernetes.io/) container-driven, cloud-native cluster and application/workload platform
* [AWS Elastic Kubernetes Service (EKS)](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html) Amazon's managed Kubenetes-as-a-service platform
* dozens of other components dancing around the above, coordinated through Terraform recipes

## Quick start

Build and run geodesic

```bash
make all
```

Sign into AWS SSO _within geodesic_ via:
```bash
aws sso login --profile sso
```

Verify authorization is setup properly by running `assume-role`:

```bash
assume-role                      # see all roles you can jump to interactively
assume-role xilo-identity # jump into a role to run commands against
```

You will also want to make sure your VPN is setup as this will allow you to connect to our live Kubernetes clusters with `kubectl` inside of Geodesic.

1. Download the [AWS Client VPN](https://docs.aws.amazon.com/vpn/latest/clientvpn-user/client-vpn-connect-macos.html).
2. Once open, go to the "Manage Profiles" settings view and add a profile. Use the configuration file in `rootfs/etc/vpn/core-use1-network.ovpn`.
3. Hit connect! Connecting should take you to Jumpcloud (our SSO provider) for sign in. If all was successful you should be good to go!

Verify this is working by setting your active cluster and listing out running pods and switching between namespaces:

```bash
set-cluster core-use1-auto    # This cluster holds all our pods running CI/CD infrastructure.
kubectl get pods -A
kubens echo
kubectl get pods -A
kubens default
kubectl get pods -A

set-cluster plat-use1-dev # This cluster is our live dev environment that `main` is deployed to.
kubectl get deployments -A
```

Make sure you've also installed local dependencies and precommit hooks.

```bash
brew bundle
pre-commit install
```

## Geodesic Shell

[Geodesic](https://docs.cloudposse.com/tutorials/geodesic-getting-started/) is a cloud automation shell. It's the
fastest way to get up and running with a rock solid, production grade cloud platform built on top of strictly Open
Source tools.

### Full Setup

1. Ensure Docker is running. Before contributing, install [pre-commit hooks](#using-pre-commit-hooks) detailed below.

2. Building geodesic

    If using an ARM based architecture like Mac M1 or M2 (or etc) add the following env var to your profile

    ```console
    export GEODESIC_DOCKER_EXTRA_ARGS="--platform linux/amd64"
    export PATH=$HOME/.local/bin:$PATH
    ```

    For all architectures run this to build geodesic binary equal to the `APP_NAME` in the `Makefile`.

    NOTE: The `sudo` command should not be needed. This should install the geodesic binary to `/usr/local/bin` on non-M1 and to `~/.local/bin` on M1.

    ```console
    make all
    ```

    Once inside the shell, `/localhost` refers to the user's `$HOME` on the host machine which is added as a symbolic link
    to `/localhost`, so absolute paths on the host, for example `/Users/fred/Documents`, will also work inside the shell, as
    long as they refer to files and directories under `$HOME`. Navigate to `/localhost` as you would `~/` to access the
    files as represented on the host machine; this is useful for development.

    It is a good practice to rebuild the image when starting a new branch from `main` where package updates could have occurred.

3. The shell can be started without building by running:

    ```console
    make run
    ```

    or

    ```console
    xilo
    ```

### Preferences

Create a geodesic preferences directory of scripts that will be auto loaded upon the start of the container.

```console
mkdir -p ~/.geodesic/preferences.d
```

Add an `init.sh` file. This file can be named anything. Here is an example.

```console
# kubectl
alias k="kubectl"

# enable removing commands from history if prefixed by a space
export HISTCONTROL=ignoreboth
```

Relaunch geodesic and the new alias will be ready to go.

```console
$ make run
...
⨠ alias k
alias k='kubectl'
```

### Custom Project Path

You can now pass extra arguments to the `docker` command that launches Geodesic by exporting the environment variable
`GEODESIC_DOCKER_EXTRA_ARGS` in the shell before running `geodesic`. (You will, of course, have to `make build` and
`make install` first to upgrade to this Geodesic version and enable this feature.) The value of
`GEODESIC_DOCKER_EXTRA_ARGS` is included _unquoted_ on the `docker` command line so that you can include multiple
arguments. Because this affects the `docker` command that launches Geodesic, the normal
[customization mechanisms](https://github.com/cloudposse/geodesic/blob/master/docs/customization.md) will not work to
set `GEODESIC_DOCKER_EXTRA_ARGS`; it must be set in the shell before launch. You can do this on the command line or in
an alias if you like. For example:

```console
GEODESIC_DOCKER_EXTRA_ARGS="-v /opt:/opt" geodesic
```

## atmos CLI

The [`atmos`](https://github.com/cloudposse/atmos) CLI is a universal tool for DevOps and cloud automation, it allows
deploying and destroying Terraform and helmfile components, as well as running workflows to bootstrap or teardown all
resources in an account.

Atmos is controlled by the `atmos.yaml` which is located in `rootfs/etc/atmos/atmos.yaml`

```console
atmos describe stacks --components=vpc
```

## Using `pre-commit` Hooks

This repository uses [pre-commit](https://pre-commit.com/) and
[pre-commit-terraform](https://github.com/antonbabenko/pre-commit-terraform) to enforce consistent Terraform code and
documentation. This is accomplished by triggering hooks during `git commit` to block commits that don't pass checks
(e.g. format, and module documentation). You can find the hooks that are being executed in the
[`.pre-commit-config.yaml`](.pre-commit-config.yaml) file.

You can install [pre-commit](https://pre-commit.com/) and this repo's pre-commit hooks.

### Install on OSX

```console
brew bundle install
```

This path will have to be saved in the shell profile for the brew coreutils to take precedence over old OSX
binaries.

```console
export PATH="/usr/local/opt/coreutils/libexec/gnubin:$PATH"
```

### Install on Linux

```console
pip install pre-commit
```

### Configuration

Run `pre-commit`

```console
pre-commit install --install-hooks
```

Run the following command to rebuild the docs for all Terraform components using `pre-commit`.

```console
make rebuild-docs
```

## Notable Documents

### Architectural Decision Records

This is a collection of architectural decision records in the
[Markdown Architectural Decision Records](https://adr.github.io/madr/) format.

[Architectural Decision Records](docs/adr#architecture-decision-records)
