To hook up debugging via vscode, create a .vscode folder in the root project directory.  Add one of the following two configurations into a file called 'launch.json' in that .vscode directory.

master branch
`{
  // Use IntelliSense to learn about possible attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Main",
      "type": "node",
      "request": "launch",
      "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/vue-cli-service",
      "runtimeArgs": ["electron:serve", "--remote-debugging-port=5173", "--sourcemap", "."],
      "sourceMaps": true,
      "windows": {
          "runtimeExecutable": "${workspaceFolder}/node_modules/.bin/vue-cli-service"
      }
    },
    {
      "name": "Renderer",
      "port": 5173,
      "request": "attach",
      "type": "chrome",
      "webRoot": "${workspaceFolder}",
      "timeout": 30000
    }
  ],
  "compounds": [
    {
      "name": "Main + Renderer",
      "configurations": ["Main", "Renderer"],
    }
  ]
}`