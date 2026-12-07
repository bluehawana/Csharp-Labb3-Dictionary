# Vocabulary trainer (C# lab 3)

A C# class library for creating, storing and practising vocabulary lists in several languages, with word lists saved in a local MongoDB database. Built as lab 3 of a C# course at IT-Högskolan (2023).

## What the assignment asked for

A shared class library with three classes, used by a console app and a WinForms app:

- `WordModel`: one word with its translations, plus the from/to language indexes used in practice.
- `WordListModel`: the MongoDB document for a list (`Id`, `Name`, `Languages`, `Words`).
- `WordList`: load and save lists, add and remove words, count and list words sorted by language, and pick a random word to practise.

## What is in this repository

| Folder | Contents |
| --- | --- |
| `Labb3Library/` | The class library (`WordModel`, `WordListModel`, `WordList`), using MongoDB.Driver |
| `Labb3Test/` | A .NET 6 console program that loads a list named `mylist`, prints its words and asks for one translation |
| `Labb3` | A git submodule reference without a `.gitmodules` file, so its contents cannot be cloned from here |

## How to run

1. Start MongoDB locally on `127.0.0.1:27017` (the connection string is set in `WordList.cs`).
2. Run the test program:

```bash
dotnet run --project Labb3Test
```

The program expects a list named `mylist`; the commented-out lines at the top of `Labb3Test/Program.cs` create it.

## Status

Course lab. The console app with command-line arguments and the WinForms app described in the assignment are not part of this repository. Build output (`bin/`, `.vs/`) is committed.
