# Debugging scripts from Ruby GEMS

You can debug any Ruby gems with executables the same way as your own scripts. The only trouble is finding the executable Ruby script to use for your launch settings. The scenarios below may help you to locate them/it on your system. For demonstration purposes, assume we want to run a `rails server`. If you're intending to debug something else, replace `rails` with the command you want to debug.

## Linux or Mac OSX
### Using bundler
Install the bin stubs (the executable ruby scripts) for the gems you have told bundler about (in your `Gemfile`) in the workspace bin folder with `bundler install --binstubs`. Then use `${workspaceRoot}/bin/rails` as the process path.

If you don't want the bin stubs installed, you'll have to look at the other scenarios below.

### With a single ruby version installed - or using rvm
In a terminal, type: 
```
less `which rails`
```
If the file has ruby code in it, then that's the file you want. Type `which rails` to get the process path. If it doesn't, it should have a line with something like `/usr/bin/ruby /path/to/rails/script/rails`. You'll need the last path in that line as your process path.

### Using rbenv
In a terminal, type `rbenv which rails` to get the process path.

## Windows

Your gem executable scripts will be in the same path as your ruby executable. Which, if you've used the RailsInstaller, will give you something like `C:\RailsInstaller\Ruby2.2.0\bin\rails` for your process path. 

___Note:___ don't use the `.bat` file, that's a wrapper so you the rails script can be run for the command line.

# Setting up your launch

Open your VS Code `launch.json` file (Click the gear icon on the debug sidebar) and set the `"program"` string to the __process path__ you identified above. e.g. `"program": "/Users/Hooky/.rbenv/versions/2.2.0/bin/rails"`.

Set the `"args"` object to an array of argument string you need to pass to the process you are debugging. For our example we would use: `"args": ["server"]`.

# Using the "attach" option
You can use the same settings for the attach configuration for standard debugging, just use the process path above as your script file to run with `rdebug-ide`.



