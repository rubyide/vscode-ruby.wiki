# Example Configurations

These examples are designed to show how to use the debugger setup in common situations. They can be used as a baseline for debugging your own scripts.

Each of these code blocks would be placed inside the `configurations` array of the `launch.json` file structured as:
```json
{
	"version": "0.2.0",
	"configurations": []
}
```

These examples have deliberately varying path structure, so you may have to mix and match to get something that's good for your system.


### Rails
This will run the rails server at the workspace root. It assumes that the binstubs have been installed with `bundler install --binstubs`.

```json
{
	"name": "Rails server",
	"type": "Ruby",
	"request": "Launch",
	"cwd": "${workspaceRoot}",
	"program": "${workspaceRoot}/bin/rails",
	"args": ["server"]
}
```

### Rake
This will run the a rake task.
It assumes ruby-debug-ide was installed with bundle and runs it with `bundler exec`.
It also assumes bundler is available in your PATH.

```json
{
	"name": "Rake db:migrate",
	"type": "Ruby",
	"request": "Launch",
	"cwd": "${workspaceRoot}",
	"program": "${workspaceRoot}/vendor/rake",
	"useBundler": true,
	"args": ["db:migrate"]
}
```

### RSpec

#### Running all your specs
This will run all of the specs with some extra settings passed.

```json
{
	"name": "RSpec - all",
	"type": "Ruby",
	"request": "Launch",
	"cwd": "${workspaceRoot}",
	"program": "/usr/bin/rspec",
	"args": [
		"--require", "spec_helper",
		"--require", "rails_helper",
		"--format", "documentation"
		]
}
```

#### Running only the current open spec file
This will run RSpec, but only on the currently open spec file. If the current file isn't a spec file, RSpec will fail with 'no specs found' or some such error.

```json
{
	"name": "RSpec - open spec file",
	"type": "Ruby",
	"request": "Launch",
	"cwd": "${workspaceRoot}",
	"program": "${workspaceRoot}/bin/rspec",
	"args": ["${file}"]
}
```

### Cucumber
Run all your cukes.

```json
{
	"name": "Cucumber",
	"type": "Ruby",
	"request": "launch",
	"cwd": "${workspaceRoot}",
	"program": "${workspaceRoot}/bin/cucumber"
}
```