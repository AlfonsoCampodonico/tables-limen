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
