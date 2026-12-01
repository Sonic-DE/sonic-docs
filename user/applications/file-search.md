---
title: Finding files and keeping tags safe
description: How SonicDE finds files without an index, and how to keep tags and ratings when you copy files.
source_url: https://userbase.kde.org/Baloo
source_authors: [KDE UserBase contributors]
license: CC BY-SA 4.0
license_url: https://creativecommons.org/licenses/by-sa/4.0/
checked_against: "sonic-workspace (runners/filesearch/), sonic-frameworks-io-extras (filenamesearch/), sonic-frameworks-file-metadata (usermetadata.cpp); read from code, not clicked through"
---

# Finding files and keeping tags safe

SonicDE finds files without a file indexer. Nothing runs in the background to read your files, and no database about them is kept.

## In the application launcher

Type at least two letters of a file or folder name in [KRunner](../desktop/krunner.md) or a launcher menu. Once you pause typing for a second, the **File Search** plugin looks through your home folder:

- It matches names, ignoring upper and lower case. Exact names come first, then names that start with what you typed, then the rest.
- Results are grouped by type, such as Documents, Images, Audio and Folders.
- Hidden files and folders, whose names start with a period (`.`), are left out, and so are folders such as `node_modules` that hold many files nobody looks for by name.
- **Open Containing Folder** shows the file in the file manager.

When your distribution keeps a `plocate` database that was updated in the last two days, the launcher answers from it at once. Otherwise the first search reads the names in your home folder, up to eight folders deep, and later searches in the same session reuse them.

To turn file results off, clear **File Search** in the [Search](../settings/search.md) module.

## In Ecco

[Ecco](ecco.md) searches file names or file contents in the current folder or everywhere. See [Finding files and searching in files](ecco.md#finding-files-and-searching-in-files) for the options and the programs that make it faster.

## Tags, ratings and comments

[Ecco](ecco.md) stores tags, ratings and comments in extended attributes in the file system, next to the file itself: `user.xdg.tags`, `user.xdg.rating` and `user.xdg.comment`. On Linux, to show them, run this in a terminal:

```sh
getfattr -d /path/to/file
```

You may need to install the package that provides `getfattr`, which is usually `attr`.

To search recursively under `/home`:

```sh
getfattr --absolute-names -dR /home 2> /dev/null
```

To open a text file found this way right from [Terminal](terminal.md), you can add a [web search keyword](../settings/web-shortcuts.md) with this URL and give it a name such as `000ffoxopener`:

```text
file:///\{@}
```

You can then right-click the highlighted file name in Terminal and use that keyword to open it in your browser.

Some file systems don't support extended attributes at all, for example FAT32, which most USB flash drives use. Copying files to such a volume loses their tags.

Most command-line utilities, such as `cp`, `tar` and `rsync`, won't copy extended attributes without additional flags either. So unless you only use SonicDE's tools and Linux file systems like ext4, XFS or Btrfs (this isn't a complete list), and you change your backups to include extended attributes, your tags can get lost one way or another.

In some ways, extended attributes are the right place for this information. However, Linux has no core API that would preserve them by default and interpret them consistently, so there are many ways to lose your tags.
