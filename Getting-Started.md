This getting started guide assumes you are using Novo-G to build and/or run the benchmark.

## Download the benchmark
The easiest way to download the benchmark, and code from GitHub in general, is to clone the repo using SSH. To do this, all you need to do is add the _public_ SSH key for your user on the system you want to us and pull the repo using the SSH version of the clone command.

### Creating an SSH key
For a more detailed explanation as what the commands are doing, or just SSH authentication in general, check out [www.ssh.com](https://www.ssh.com/ssh/keygen/). In this short explanation, we'll be using the `ssh-keygen` without arguments to create the most basic public-private key pairing.

To generate your key, use the following command in an active shell:
```
ssh-keygen
```

This will use the default algorithm (2048-bit key RSA). Alternatively, the _-t_ flag can be used to specify the target algorithm and the _-b_ flag can be used to specify the key size (in bits). While the default settings are sufficient for our purposes, the following commands illustrate a few options:
```
ssh-keygen -t rsa -b 4096
ssh-keygen -t dsa
ssh-keygen -t ecdsa -b 521
ssh-keygen -t ed25519
```

After you enter the `ssh-keygen` command, you'll be prompted three times. Just press enter each time without entering anything.

The first prompt should ask where you would like to save your key. Unless there is a specific reason, the default location `/home/UFAD/<gatorlink>/.ssh/id_<algorithm>` is ideal. Remember where this location is, because we will be using accessing it every time we need to add this SSH key somewhere.

The second prompt is to enter a passphrase. This is used to encrypt the key. While this is more secure, for our application this is optional. Hitting enter without entering a phrase will result in no passphrase used. The third prompt should just be confirming the passphrase (or lack thereof).

At this point, you should just have to wait until the output stops. The public and private keys are now located in the directory showed earlier (~/.ssh by defualt). There should be two verions of the key. For RSA they would be _id\_rsa_ and _id\_rsa.pub_. The first one, _id\_rsa_ is the private key. Never, ever copy this somewhere else or give this out. It is private... The other, _id\_rsa.pub_ is the public key. When a server requests a key, this is the one they are referring to. More often than not, they simply want you to copy and past the contents of this file into a box.

### Add your SSH keys to GitHub
Once you have your SSH key, you need to give it to your GitHub account. Note, you will need a key per device accessing GitHub. Since the servers use a NFS system for home directories, you only need a single SSH key for the entire cluster.

Log into your GitHub account. In the top right-hand corner, click on your avatar to expand the menu. From that menu, select _Settings_. On the left-hand side of the screen you should see a menu labeled _Personal settings_. Select the seventh tab, _SSH and GPG keys_. This will bring you to the page where you can give GitHub your authentication keys.

At the top of the screen, you should see _SSH keys_. To the right of that, select the green button labeled _New SSH key_. This will take you to a new screen. In the _Title_ box, give the key a meaningful title. For example, for your key on Novo-G, perhaps the title could be _Novo-G_. This is really just for organizational purposes.

In the _Key_ box, copy and paste the contents of _id\_<algorithm>.pub_. If you used the default settings, the file should be called _id\_rsa.pub_ and be located in `/home/UFAD/<gatorlink>/.ssh`.

When everything is done, select the _Add SSH key_ button located directly under the _Key_ box. This should take you back to the _SSH and GPG keys_ page where your new key should now be displayed.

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
Before you can build or run the benchmark, you will first need to configure your environment. When using the compute cluster, we can do this using the following commands:
```
module load tbb ispc embree
scl enable devtoolset-7 bash
```

The first command, `module load tbb ispc embree`, uses the [environment modules](http://modules.sourceforge.net/) available on the servers. These are used to import tools that you may wish to use while avoiding tool conflicts. In this case, the module load command is loading the default versions of the TBB module, ISPC module, and the Embree module.

The second command, `scl enable devtoolset-7 bash`, is used to enable a newer version of GCC in CentOS. The issue we have on the servers is that CentOS, by default, uses older versions of a bunch of different tools. This is because it's typically the most stable option, and for enterprise applications this is desirable. Unfortunately, this means that the GCC used by default on the servers is 4.8.5. The issue with this is that Embree requires C++14, which is not supported by GCC 4.8.5. So by switching to devtoolset-7, the version of GCC used now is 7.3.1.

At this point, you should have everything configured appropriately for building and running the benchmark on the servers. You will either need to do this every time you log into a server, or add these commands to your _.bashrc_ file. While the first option is a little more work, it will prevent tool conflicts in the future when you forget what you imported in your _.bashrc_.

## Build the benchmark
Fortunately, the benchmark comes with two build scripts; _build.sh_ and _quick\_build.sh_. Unfortunately, they are both a little janky. These two scripts need to be replaced with make files as soon as possible. Before you use either script, make sure that your environment is configured appropriately.

The _build.sh_ script is a full build of the benchmark. It builds all of the sub-tools needed for the benchmark to run, builds the ISPC wrapper, links all of the object files, and creates the final executable. This needs to be run at least once. There will not be any output, and will take a few minutes to build.

The _quick\_build.sh_ file can be used after at least one full build has been done. It's a small subset of the build steps used in the _build.sh_ script that runs a LOT faster. This is useful when you're testing changes made to the benchmark.

Again, we should be working on replacing these scripts with something more stable.

## Run the benchmark
At this point, running the benchmark should be the same as running the [Path Tracer Embree tutorial](https://www.embree.org/tutorials.html). In this section we'll discuss the easiest way to confirm the benchmark is working correctly.

Navigate to `</path/to/repo>/pathtracer_benchmark/tutorials/pathtracer/`. Use `mkdir models && cd models` to create a folder to hold the tutorial models and navigate into it. Use the following two commands to download and unpack the tutorial models:
```
wget https://github.com/embree/models/releases/download/release/crown.zip && unzip crown.zip
wget https://github.com/embree/models/releases/download/release/asian_dragon.zip && unzip asian_dragon.zip
```

Use `cd ..` to get back to the directory with the _pathtracer_ executable. The last step is to run the following command:
```
./pathtracer -c models/crown/crown.ecs
```

If everything worked correctly, a box should open and shortly after you should start seeing images pop up. You should also see a lot of text being dumped into your shell. 