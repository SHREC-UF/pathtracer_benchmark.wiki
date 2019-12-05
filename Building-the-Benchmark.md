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