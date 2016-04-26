## Launch debugger from VS Code directly
Open the ruby app root folder in your VS Code, add below section to your `launch.json` configuration part:

```
{
	"name": "Rake",
	"type": "Ruby",
	"request": "launch",
	"cwd": "${workspaceRoot}",
	"program": "/Users/rebornix/.rvm/rubies/ruby-2.2-head/bin/rake",
	"args": ["task_name"] //
}
```
Change `program` to the exact location of rake on your devbox and put task name or environment setting in `args`
Then click Debug, our extension will launch Rails directly for you.