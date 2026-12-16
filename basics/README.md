shell# Shell basics

This repository contains Bash scripts from the Holberton School shell basics
project. The exercises practice navigating directories, listing files, and
working with files and directories.

## Running the scripts

Run a script from the repository root, for example:

```sh
./basics/0-current_working_directory
```

Many exercises operate on the current working directory. Exercise 10 changes
the caller's directory only when sourced:

```sh
cd /tmp
cd /var
source /path/to/holbertonschool-shell/basics/10-back
```

Some scripts expect the paths and files named in their exercise descriptions
to exist under `/tmp`.

## Exercises

| Script | Purpose |
| --- | --- |
| `0-current_working_directory` | Print the absolute path of the current directory. |
| `1-listit` | List the current directory's contents. |
| `2-bring_me_home` | Change to the home directory. |
| `3-listfiles` | List the current directory in long format. |
| `4-listmorefiles` | List all entries, including hidden ones, in long format. |
| `5-listfilesdigitonly` | Show all entries in long format with numeric user and group IDs. |
| `6-firstdirectory` | Create `/tmp/my_first_directory`. |
| `7-movethatfile` | Move `/tmp/betty` into `/tmp/my_first_directory`. |
| `8-firstdelete` | Delete `/tmp/my_first_directory/betty`. |
| `9-firstdirdeletion` | Remove `/tmp/my_first_directory`. |
| `10-back` | Change to the previous working directory. |
| `11-lists` | List the current directory, its parent, and `/boot`, including hidden entries. |
| `12-file_type` | Print the file type of `/tmp/iamafile`. |
| `13-symbolic_link` | Create `__ls__` as a symbolic link to `/bin/ls`. |
| `14-copy_html` | Copy missing or newer HTML files to the parent directory. |
| `15-lets_move` | Move entries beginning with an uppercase letter to `/tmp/u`. |
| `16-clean_emacs` | Delete files ending in `~` from the current directory. |
| `17-tree` | Create `welcome/to/school` in the current directory. |
