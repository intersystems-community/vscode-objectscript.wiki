It is possible to configure VSCode-ObjectScript to edit code directly on the server. Useful in cases when source code stored in SCM as XML and used SourceControl class in Studio.
It can be configured as [multi-root workspaces](https://code.visualstudio.com/docs/editor/multi-root-workspaces), the feature from VSCode.
First of all, you should configure the connection to InterSystems as described [here](https://github.com/daimor/vscode-objectscript/wiki/Connect-to-InterSystems-IRIS).

Add any file with extension `.code-workspace`, with content similar to this.
```JSON
{
  "folders": [
    {
      "name": "my-project",
      "path": ".",
    },
    {
      "uri": "isfs://my-project",
      "name": "server"
    }
  ],
  "settings": {
    "objectscript.serverSideEditing": true
  }
}
```
**Important**, `my-project` in `isfs://` uri, should be the same as the name of any folder where we will have settings for the connection.  

When you save this file, VSCode will show you a button with an offer to open this as workspace. Do it.
With the next start of VSCode, you will see two folders in the root with the names described in `.code-workspace` file. `server` folder if expanded will show any code on configured server and namespace, routines and classes in one place. You can now edit this code. If you have SourceControl class, it should be configured the way, to export files in the same location which used in VSCode workspace.

Example with connection to different namespaces on the same server.
```JSON
{
  "folders": [
    {
      "name": "myapp",
      "path": ".",
    },
    {
      "uri": "isfs://myapp",
      "name": "server",
    },
    {
      "uri": "isfs://myapp?ns=USER",
      "name": "user",
    },
    {
      "uri": "isfs://myapp?ns=%SYS",
      "name": "system",
    },
    {
      "uri": "isfs://user@directserver:port?ns=%SYS",
      "name": "system",
    }
  ],
  "settings": {
    "files.exclude": {},
    "objectscript.conn": {
      "active": true,
      "username": "_system",
      "password": "SYS",
      "ns": "MYAPP",
      "port": 52773,
    },
    "objectscript.serverSideEditing": true
  }
}
```

CSP support
---
To get access to edit CSP files on a server, you can configure uri in format `isfs://myapp{csp_application}?csp`
For example: 
```
"uri": "isfs://myapp/csp/user?csp"
```
Will give you access to the content of `/csp/user` CSP application, where flag `csp` is mandatory. Any changes in this virtual folder will be saved on the server.

Filters
---
There are some more filtering options.
- `isfs://myapp?type=cls`, will show only classes
- `isfs://myapp?type=rtn`, will show only routines, mac, int and inc files
- `isfs://myapp?generated=1`, will show generated files as well as not generated
- `isfs://myapp?filter=%Z*.cls,%z*.cls,%Z*.mac`, comma-delimited list of search options, ignores `type`
- `isfs://myapp?flat=1`, a flat list of files does not split packages as folders.
`flat` and `generated` can be combined with each other, and with `type` or `filter`. When `filter` specified `type` ignored.