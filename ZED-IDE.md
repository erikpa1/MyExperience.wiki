# Add ignored files and folders for search

For ZED settings in .zed/settings.json add:

```json
{
  "file_scan_inclusions": ["**/local.settings.json"]
}
```

# LSP Problems and support

## Golang

```bash
go install golang.org/x/tools/gopls@latest
gopls version
```

Probably some usefull settinsg for zed config:

```bash
{
  "code_lens": "on",

  "lsp": {
    "gopls": {
      "initialization_options": {
        "hints": {
          "assignVariableTypes": true,
          "compositeLiteralFields": true,
          "compositeLiteralTypes": true,
          "constantValues": true,
          "functionTypeParameters": true,
          "parameterNames": true,
          "rangeVariableTypes": true
        }
      }
    }
  }
}
```

## C#

To install LSP use:

```bash
dotnet tool install --global csharp-ls
```