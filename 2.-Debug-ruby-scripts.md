Let's start with a sample ruby project with following folder structure

```
.vscode/
  launch.json
main.rb
```

The main.rb is simple as 

```
# Variables and expressions.
a = 10
b = 3 * a + 2
printf("%d %d\n", a, b);
```

And you have only one section in your `launch.json`

```
{
  "version": "0.2.0",
  "configurations": [
      {
          "name": "Ruby Debug",
          "type": "Ruby",
          "request": "launch",
          "program": "${workspaceRoot}/main.rb",
          "stopOnEntry": false
      },
  ]
}
```

Let's set a breakpoint at Line 3 of `main.rb` then go to debug view of VS Code click the green start button. The code will stop at Line 3 with stack traces and local variables loaded.