# renamer

A simple Go CLI tool to batch rename files in a specified directory following a particular naming pattern.

## Overview

This tool walks through the `./examples` directory (by default) and groups files sharing a base name and extension. It then renames them using a consistent pattern like `<base> - <n> of <total>.<ext>` (e.g., `Episode - 2 of 10.mp4`). The tool is particularly useful for organizing episodic media, sequential images, or any set of files following a similar naming schema.

- **Dry run by default**: The program prints intended renames without performing any file operations unless `-dry=false` is set.
- **Pattern recognition**: Expects filenames in the format `<name>_<number>.<ext>`, e.g., `Episode_02.mp4`.
- **Batch renaming**: Groups and renames files accordingly, appending an order indicator.

## Usage

1. Place your files to be renamed inside an `examples` directory relative to where you run the tool.
2. Run the program:

```sh
go run main.go
```

By default, this prints the file operations it would perform (dry run).

### To perform actual renaming:

```sh
go run main.go -dry=false
```

## Example

Suppose you have these files in the `examples` folder:

```
Episode_01.mp4
Episode_02.mp4
Episode_03.mp4
```

Running the tool will print:

```
mv examples/Episode_01.mp4 => examples/Episode - 1 of 3.mp4
mv examples/Episode_02.mp4 => examples/Episode - 2 of 3.mp4
mv examples/Episode_03.mp4 => examples/Episode - 3 of 3.mp4
```

If you run with `-dry=false`, they will actually be renamed.

## Options

- `-dry` (default: `true`): If set to `false`, renaming will be performed. When `true`, only a preview (`mv ... => ...`) is printed.

## Pattern Details

- Recognizes names in the format `<base>_<number>.<ext>`.
- Groups all files matching the same `<base>.<ext>` before renaming.
- Example recognized input: `ShowTitle_01.mkv`, `ShowTitle_02.mkv`, ...

## Dependencies

- [golang.org/x/text/cases](https://pkg.go.dev/golang.org/x/text/cases)
- [golang.org/x/text/language](https://pkg.go.dev/golang.org/x/text/language)

Install dependencies with:

```sh
go get golang.org/x/text/cases
go get golang.org/x/text/language
```
