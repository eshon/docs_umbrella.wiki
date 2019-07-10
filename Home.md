# Troubleshooting & FAQ

_Having trouble with `go-filecoin`? Here are some common errors (and their fixes), as well as answers to frequently asked questions._

_Note: This wiki focuses on `go-filecoin`. For questions about the Filecoin Project at large, see the [Filecoin Project FAQ](https://filecoin.io/faqs/)._

### Table of contents
[[toc]]

### Installing from binary

* **Error: “go-filecoin” is damaged and can’t be opened. You should move it to the Trash." (MacOS) <br />**
This is due to Mac's default protection settings. On MacOS before Sierra, go to `System Preferences > Security & Privacy > General`. Select `Allow apps downloaded from: Anywhere`. (Allowing the individual application doesn't work.)

```sh
> etst
```

### Downloading and building from source
