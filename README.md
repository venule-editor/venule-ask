# venule-ask

Ask Claude about your code in [Venule](https://github.com/venule-editor/venule), and let it propose changes that you accept or drop.

![A change that Claude proposes, below the file](assets/review.png)

```sh
ven plugin add venule-editor/venule-plugin-ask
```

It runs [Claude Code](https://code.claude.com), which has to be installed. Sign in there once: run `claude` in a terminal and type `/login`. A Claude subscription and an API key from the Claude Console both work. This plugin never sees or stores either.

| Keys | What they do |
| --- | --- |
| `Space a q` | ask about the selected text, or the whole file |
| `Space a Q` | ask more about the last answer |
| `Space a e` | say what to change in the selected lines, or anywhere in the file. You see the change first: `Enter` makes it, `Esc` drops it, and `u` takes it back later |
| `Space a E` | after `Esc`: say what to do differently |
| `Space a x` | stop Claude |

Go on working in the meantime. An answer never interrupts your typing, it waits until you leave insert mode. A proposal finds its lines again if they have moved, and says so if they are gone.

`:` also finds "Show Claude's last answer" and "Show Claude's last proposal".

## What is sent

Only when you use one of these commands: the file on screen as it is in the editor, unsaved changes included, its path in the project, what you selected and what you typed. Of a file over 100 KB only the 300 lines before and after the place are sent. Think of that in files with passwords in them.

Claude cannot run or change anything. It gets no tools, and the project's own Claude settings, hooks and `CLAUDE.md` are not loaded. The conversation is not kept on your disk.

## Settings

In `~/.config/venule/config.toml`:

```toml
[plugins.venule-ask]
model = "sonnet"          # or "opus", "haiku", or a model's full name
read_project = false      # true: Claude may also read other files in the project, which takes longer

[plugins.venule-ask.keys]
ask = "aq"                # Space a q; "" takes the shortcut away
```

## Work on it

```sh
ven plugin add ~/code/venule-plugin-ask     # links your folder
ven plugin test ~/code/venule-plugin-ask    # runs the tests, Claude is not asked
```
