## Vim

Editing

- `x .` delete char, repeat
- `dd .` delete line, repeat
- `>` indent right
- `<` indent left
- `>G .` indent block, repeat
- `A; j.` append eol semicolun, repeat
- `A` insert at end of line
- `viw` visually select a word
- `viw c` visually select a word and change
- `o` go to other end of selected word
- `cw` delete word
- `ciw` delete word and insert
- `daw` delete word
- `dap` delete paragraph
- `x` delete character
- `dw` delete word forward
- `db` delete word back
- `[i] <C-w>` delete back one work
- `[i] <C-u>` delete back to line start

Window Management

- `zz` set buffer middle to line

Jumping

- `*` jump between chars under cursor
- `f{char}` jump to next char
- `F{char}` jump to previous char
- `;` repeat previous jump to char froward
- `,` repeat previous jump to char back

Recording

- `qx{changes}q` record changes
- `@x` perform recording

Command Line

- `[c] <C-w>` delete back one word
- `[c] <C-u>` delete back to line start
- `[c] %` all lines in buffer

Ranges

- `[c] :'<,'>normal .` repeat action across range
- `[c] normal` run keymap
- `[c] :%normal A;` insert eol semin-colon to each line in buffer
- `[c] :'<,'>normal i//` add comment to each line in range

## Modes

- `{0-9} {command}` repeat command n times
- `R` replace mode
- `v` visual character mode
- `V` visual paragraph mode
- `<C-v>` visual block mode

- `:read !{cmd}` print command output to buffer
- `:write !{cmd}` use buffer as input for command
- `:[range]!{cmd}` use range as input for command
- `q:` command-line window

## WebStorm

- `<f1>` view documentation
- `<f2>` jump to problem
- `<alt> <cr>` action menu
- `<ctl> t` refactor menu
- `<cmd> <opt> l` reformat
- `<opt> <up>` expand selection
- `<opt> <down>` reduce selection
- `<cmd> <shift> <up>` move selection up
- `<cmd> <shift> <down>` move selection down
- `<ctrl> g` select next same word
- `<ctl> d` duplicate line
- `<cmd> e` recent files
- `<cmd> b` go to declaration

Params:

- `<cmd> p` show param signature in function