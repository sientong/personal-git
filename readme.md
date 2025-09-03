# Readme

## About

This project is inspired by `libwyag.py`, a minimal implementation of a Git-like version control system. The goal is to explore and understand the inner workings of Git by building a simplified version.

## Features

- Basic repository initialization
- Object storage and retrieval
- Commit creation and history traversal
- Branching and merging

## Requirements

- Python 3.6+
- No external dependencies (pure Python implementation)

## Usage

1. Clone the repository

2. Make `wyag` executable:
    ```bash
    chmod +x libwyag.py
    ```

3. Run the script:
    ```bash
    wyag <command> [options]
    ```

3. Available commands:
    - `wyag init [path]`: Initialize a new repository
    - `wyag cat-file TYPE OBJECT`: Display the content of an object
    - `wyag hash-object [-w] [-t TYPE] FILE`: Compute object ID and optionally write it to the object database
    - `wyag log OBJECT`: Show commit logs
    ```bash
    wyag log e03158242ecab460f31b0d6ae1642880577ccbe8 > log.dot
    dot -O -Tpdf log.dot
    ```
    - `wyag ls-tree OBJECT [PATH]`: List the contents of a tree object
    - `wyag checkout COMMIT [--] [PATH...]`: Checkout a commit
    - `wyag tag [-a] [-m MSG] TAG [OBJECT]`: Create a tag
    - `wyag branch [BRANCH] [COMMIT]`: Create or list branches
    - `wyag show-ref`: List references
    - `wyag update-ref REF OBJECT`: Update a reference to point to a specific object
    - `wyag rev-parse [--verify] [--sqz] [--abbrev=WIDTH] [--symbolic] [--symbolic-full-name] NAME...`: Parse revision names
    ```bash
    wyag rev-parse --wyag-type commit HEAD
    ```
    - `wyag ls-files --verbose`: Display detailed information about files in the index
    - `wyag check-ignore [PATH...]`: Check if files are ignored by `.wyagignore`
    - `wyag status`: Show the working tree status
    - `wyag rm [PATH...]`: Remove files from the working tree and index
    - `wyag add [PATH...]`: Add file contents to the index
    - `wyag commit -m MSG`: Record changes to the repository

## Reference

https://wyag.thb.lt/