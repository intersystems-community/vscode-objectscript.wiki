There are few settings that control how the code will be exported to the local machine from the server. VSCode-ObjectScript expects that these settings follow the folders' structure taken for your project.

- `objectscript.export.folder` - Root for ObjectScript sources in the project. Default value - `src`. The empty value accepted and considered as a root of the project.  

- `objectscript.export.addCategory`
 - If set as `true` will add folder for particular type of file under the folder defined in `objectscript.export.folder` setting. `cls`, `int`, `mac` and `inc` files will get folder with same as type. Any other types of files goes to `oth`.
   - Accepts structure as object, where property name supposed to be as pattern (mask or RegExp) with value as folder. For instance:
     ```JSON
     {
       "%*.cls": "_cls",
       "*.cls": "cls"
     }
     ```
     Will save any percent classes in `_cls` folder, while any other classes to `cls` folder.

- `objectscript.export.atelier` - Store classes and routines in format same as in Atelier, packages as subfolders.

- `objectscript.export.generated` - Specifies that generated source code files should be exported.

- `objectscript.export.filter` - SQL filter that can be used to match the names

- `objectscript.export.category` - Specifies a category to export: CLS = classes; RTN = routines; CSP = csp files; OTH = other. Default is `*`. Used by command `Export all`.

- `objectscript.export.noStorage` - Strip the storage xml on export.  (Useful for multiple systems).

- `objectscript.export.dontExportIfNoChanges` - Don't update the local file on export if the content is identical to the server code.

Export settings also used to determine how to translate class name to file name and back. So, it's important to have correct settings, not just only for export.