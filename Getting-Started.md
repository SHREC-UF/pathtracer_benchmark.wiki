This getting started guide assumes you are using Novo-G to build and/or run the benchmark.

## Download the benchmark
The easiest way to download the benchmark, and code from GitHub in general, is to clone the repo using SSH. To do this, all you need to do is add the _public_ SSH key for your user on the system you want to us and pull the repo using the SSH version of the clone command.

### Add your SSH keys to GitHub

### Clone GitHub repositories using SSH
Using SSH to clone your repositories is marginally different than the standard way to clone, however it uses your SSH keys to authenticate your profile. This removes the need to type in your password every time you want to push/pull your code, and significantly simplifies using two-factor authentication.

The standard git command for cloning repositories is:
```
git clone [--template=<template_directory>]
                 [-l] [-s] [--no-hardlinks] [-q] [-n] [--bare] [--mirror]
                 [-o <name>] [-b <name>] [-u <upload-pack>] [--reference <repository>]
                 [--separate-git-dir <git dir>]
                 [--depth <depth>] [--[no-]single-branch]
                 [--recursive | --recurse-submodules] [--] <repository>
                 [<directory>]
```

While it looks like a lot is going on, the only argument that actually matters is _<repository>_, which is defined as:
```
<repository>
    The (possibly remote) repository to clone from. See the URLS section below for more information on specifying repositories.

```

The following URL syntaxes work for cloning remote repositories with SSH:
```
ssh://[user@]host.xz[:port]/path/to/repo.git/

An alternative scp-like syntax may also be used with the ssh protocol:
    [user@]host.xz:path/to/repo.git/

```

For GitHub, the _user_ is not your GitHub username. Instead, it's just `git`. The _host.xz_ is `github.com`. That means when using GitHub, the git clone command that uses the SSH protocol is as follows:
```
git clone ssh://git@github.com[:port]/path/to/repo.git/
```
or
```
git clone git@github.com:path/to/repo.git/
```

For the pathtracer benchmark specifically, the _path/to/repo.git/_ is `SHREC-UF/pathtracer_benchmark.git`. This means that the command you should use to clone the benchmark into your current directory is:
```
git clone ssh://git@github.com/SHREC-UF/pathtracer_benchmark.git
```
or
```
git clone git@github.com:SHREC-UF/pathtracer_benchmark.git
```

## Configure the environment

## Run the benchmark
