# The CLI

NuMake's CLI (Command Line Interface) is built to be simple and convenient to use.
You can pass arguments to the CLI as you would with any other. Arguments are parsed using `clap-rs`.

To get started, pass the `help` command to your NuMake binary like so:
<div align='center'>
<img width="1062" alt="NuMake's help page" src="https://github.com/juicermv/numake/assets/34755463/0160f0a7-244f-4eb5-ab18-e8e3c494e845">
</div>
From there, you may go ahead and browse through the various help pages in the CLI, since it would be redundant to have them here as well.

# Creating your first project
Now we can move onto partially recreating the SDL2 example from `examples/sdl2`.
Choose/create any empty directory you'd like which would act as your working and project directory for this tutorial.

## Creating the script
We'll start by setting up our script. NuMake projects are defined using a single lua script, which would preferably sit at the root of your project (not in the `src` folder for sources that utilize it, but in its parent folder.)
By default, NuMake is configured to read a script named `project.lua`, but you can name your script anything you like. Just make sure to pass the `-f` argument to the CLI.

For now, just create the file in your working directory, we'll be modifying its contents in a second.

## Getting the code
Next, create a file called `main.cpp` and just paste the [code](https://github.com/juicermv/numake/blob/main/examples/sdl2/main.cpp) into it.
This isn't a C++/SDL2 tutorial so I won't be going over it.

## Writing the script
The example script in the repo contains a couple of different targets for different compilers and architectures, but in this walkthrough we'll only go over Windows MSVC & Linux/MacOS targets. I highly recommend you read through both as they both cover slightly different fields of NuMake. You can also write both into your script.

### Linux/MacOS (any architecture)
At the moment, when compiling for unix-based systems you may use NuMake's generic target type, which requires you to manually specify the compiler and linker that will be called during the build process. For this we will use gcc. Please make sure you have `libsdl2-dev` (or your system's counterpart) installed as well.


With all of that out of the way, create your target like so:
```lua
local gcc_target = workspace:create_target("gcc")
```
In the script, targets must first be created by the workspace.
As you can see here, this is done via the `create_target` method of the `workspace` global (which is automatically initialized.)
The method takes one argument which is a string that represents the name of the target, and should be named accordingly.
We then assign the target to a local variable, which you can name whatever you want.

Next, let's specify our compiler and linker:
```lua
gcc_target.compiler = "g++"
gcc_target.linker = gcc_target.compiler
```
As you can see, this is pretty self-explanatory. 
The `compiler` and `linker` fields are strings which are used as commands to run.

Next, we'll also provide some flags to the compiler and linker. 
More specifically we'll just tell them to be verbose.
The `compiler_flags` and `linker_flags` fields are tables, 
with every flag you pass being a separate item in the table.
Some flags also take in arguments (e.g. `-o output.a`, although this specific flag is already automatically passed by NuMake)
which you should also insert in a separate table element (e.g `{"-o","output.a"}`).
```lua
gcc_target.compiler_flags = { "--verbose" }
gcc_target.linker_flags = gcc_target.compiler_flags
```

Now, this next step is only required for Linux users.
We need to add a preprocessor definition, so write the following:
```lua
gcc_target.definitions = { "linux" }
```
The definitions field is also a table of strings.

We then need to tell the linker to link against the SDL2 library:
```lua
gcc_target.libraries = { "SDL2" }
```

Now let's just specify what our output binary will be called:
```lua
gcc_target.output = "walkthrough" --- This is going to be a binary
```

Finally, we can add our `main.cpp` file to the project's sources.
```lua
gcc_target.files = { "main.cpp" }
```

Now, all we have to do is register the target with the workspace.
```lua
workspace:register_target(gcc_target)
```


You should now have a script file that looks like this:
```lua
local gcc_target = workspace:create_target("gcc")
gcc_target.compiler = "g++"
gcc_target.linker = gcc_target.compiler
gcc_target.compiler_flags = { "--verbose" }
gcc_target.linker_flags = gcc_target.compiler_flags

gcc_target.definitions = { "linux" } -- If you're on linux

gcc_target.libraries = { "SDL2" }
gcc_target.output = "walkthrough"
gcc_target.files = { "main.cpp" }
workspace:register_target(gcc_target)
```
You can now move onto *Building the project*.

### Windows/MSVC
For compiling on/for Windows, NuMake supports MSVC and MinGW. They are pretty much the same, but MinGW requires more setup for SDL2. So we won't be going over that now. If you're still interested you can check out the original example code in the repo which does cover it.
NuMake will automatically detect and use the latest MSVC installation, so there's no need to manually specify its tools.

For MSVC, we need to create the MSVC target type like so:
```lua
local msvc_target = workspace:create_msvc_target("msvc")
```
In the script, targets must first be created by the workspace.
As you can see here, this is done via the `create_msvc_target` method of the `workspace` global (which is automatically initialized.)
The method takes one argument which is a string that represents the name of the target, and should be named accordingly.
We then assign the target to a local variable, which you can name whatever you want.

Next, we need to tell NuMake to download SDL2. We can do so via the `workspace:download_zip` method, which will return the path to the extracted contents of the downloaded archive.
```lua
local sdl2_path = workspace:download_zip("https:/github.com/libsdl-org/SDL/releases/download/release-2.30.2/SDL2-devel-2.30.2-VC.zip")
```

Let's set our project's architecture next. This is by default "x64", but you can set it to any supported MSVC architecture.
```lua
msvc_target.arch = "x64" --- Change this accordingly
```

Now we need to add SDL2's include and library paths to our project:
```lua
msvc_target.include_paths = {
    sdl2_path .. "/SDL2-2.30.2/include"
}

msvc_target.library_paths = {
    sdl2_path .. "/SDL2-2.30.2/lib/" .. msvc_target.arch,
}
```

And then we will set the libraries we want our code to link against:
```lua
msvc_target.libraries = {
    "shell32.lib",
    "SDL2.lib",
    "SDL2main.lib"
}
```

A linker flag is also needed:
```lua
msvc_target.linker_flags = { "/SUBSYSTEM:WINDOWS" }
```

We also need to define `MSVC`, since the way the included SDL2 files are stored for MSVC is a bit different than for Linux/MacOS, and the C++ code checks for this definition in order to tweak itself for this.
```lua
msvc_target.definitions = { "MSVC" }
```

Now we can set out output binary's name,
```lua
msvc_target.output = "walkthrough.exe"
```

And finally add our `main.cpp` file.
```lua
msvc_target.files = {"main.cpp"}
```

Now we just need to register our target with the workspace and we're done:
```lua
workspace:register_target(msvc_target))
```

You should now have a script that looks like this:
```lua
local msvc_target = workspace:create_msvc_target("msvc")
local sdl2_path = workspace:download_zip("https:/github.com/libsdl-org/SDL/releases/download/release-2.30.2/SDL2-devel-2.30.2-VC.zip")

msvc_target.arch = "x64" --- Change this accordingly
msvc_target.include_paths = {
    sdl2_path .. "/SDL2-2.30.2/include"
}

msvc_target.library_paths = {
    sdl2_path .. "/SDL2-2.30.2/lib/" .. msvc_target.arch,
}

msvc_target.libraries = {
    "shell32.lib",
    "SDL2.lib",
    "SDL2main.lib"
}

msvc_target.linker_flags = { "/SUBSYSTEM:WINDOWS" }
msvc_target.definitions = { "MSVC" }
msvc_target.output = "walkthrough.exe"
msvc_target.files = {"main.cpp"}

workspace:register_target(msvc_target))
```

You can now move onto *Building the project*.

## Building the project
Now that you have your code and script, you have your NuMake project.
Now, all that is left for your to do is run:
```shell
numake build <TARGET> # and optionally add -f <FILE> incase your file is not named project.lua
```
And wait for the script to be processed and built.
One your project is built, you will find the built output under `.numake/out/<TARGET>/`.
When you run it, a white window with a red rectangle at its center should appear.
