# Tables in Limen

The same spreadsheet, written in [Limen](https://limen-lang.org). It reads and
writes the same `.table` files as the Rust version. The grid is drawn by the
app; the menus, toolbar, sidebar and fields around it are the platform's own.

## Run it

It needs a Limen whose `ui` module has `ui.Canvas`.

```bash
mkdir -p ~/tables
limen build tables.lmn -o tables-app
./tables-app --grant ui=window --grant ui=files --grant ui=clipboard \
    --grant fs=$HOME/tables --grant net=127.0.0.1 --grant listen=127.0.0.1
```

The tables are the files of the folder granted as `fs`. The app can reach
nothing else on the disk, apart from the CSV files you pick in its dialogs, and
no other computer.

## On iPhone and iPad

The same program is an app for Apple's simulators, on a Mac with Xcode:

```bash
limen build --target ios-simulator tables.lmn -o Tables.app \
    --grant ui=window --grant ui=files --grant ui=clipboard --grant fs=.
xcrun simctl install booted Tables.app
xcrun simctl launch booted org.limen-lang.tables
```

The list of tables is a screen, and a table is one over it. A finger scrolls
the grid; a tap chooses a cell and another one edits it. The round corners of
what is chosen take in more cells, also while a formula is written, a finger
held still brings up the menu, and columns chosen by their letters have an edge
to drag. Return goes on in the next cell and Done puts the keyboard away. There
is no MCP server there.

## Agents

`tables-app mcp` is a Model Context Protocol server with the Rust version's
tools. It passes calls to the open app, or works on the saved tables when the
app is closed.

```bash
claude mcp add --scope user tables -- /path/to/tables-app \
    --grant fs=$HOME/tables --grant net=127.0.0.1 -- mcp
```

## The code

- `engine/`: sheets, formulas, formats and CSV. It uses no capability.
- `app/`: the open tables, commands, keys, pointer, drawing, storage and MCP.
- `tables.lmn`: the program, which hands each part what it may use.

```bash
limen test
```
