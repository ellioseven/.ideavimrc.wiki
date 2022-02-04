## Help

- [Finding Action IDs](https://github.com/JetBrains/ideavim#finding-action-ids)
- [Executing Actions](https://github.com/JetBrains/ideavim#executing-actions)
- [Supported Commands](https://github.com/JetBrains/ideavim/blob/master/src/main/java/com/maddyhome/idea/vim/package-info.java)
- [Set Commands](https://github.com/JetBrains/ideavim/wiki/%22set%22-commands)

## Vim

General

- `.` repeat
- `{0-9} {command}` repeat command n times
- [editing](https://github.com/ibhagwan/vim-cheatsheet#editing)
- [folding](https://github.com/ibhagwan/vim-cheatsheet#folding)

Movement

- [movement](https://github.com/ibhagwan/vim-cheatsheet#movement)
- `<leader>o` insert line top and bottom

Editing

- `dd` delete line, repeat
- `>` indent right
- `<` indent left
- `A` insert at end of line
- `viw` visually select a word
- `o` go to other end of selected word
- `daw` delete word
- `dap` delete paragraph
- `dw` delete word forward
- `db` delete word back
- `x` delete character
- `[i] <C-w>` delete back one work
- `[i] <C-u>` delete back to line start

Window Management

- [files & windows](https://github.com/ibhagwan/vim-cheatsheet#files-and-windows)
- [tabs](https://github.com/ibhagwan/vim-cheatsheet#tabs)
- `zz` set buffer middle to line

Jumping

- `*` jump between chars under cursor
- `f{char}` jump to next char
- `F{char}` jump to previous char
- `;` repeat previous jump to char forward
- `,` repeat previous jump to char back
- `<C-I> <C-O>` cycle forward/back between known locations

Command Line

- `[c] <C-w>` delete back one word
- `[c] <C-u>` delete back to line start
- `[c] %` all lines in buffer

## Modes

- [insert](https://github.com/ibhagwan/vim-cheatsheet#insert-mode)
- [visual](https://github.com/ibhagwan/vim-cheatsheet#visual-mode)
- `R` replace mode
- `v` visual character mode
- `V` visual paragraph mode
- `<C-v>` visual block mode

## Commands: Various

- `:read !{cmd}` print command output to buffer
- `:write !{cmd}` use buffer as input for command
- `:[range]!{cmd}` use range as input for command

## Macro

- `q{char} [changes] @{char}` record and replay changes

## WebStorm

- `<leader>cr` reload config
- `<leader>gd` go to declaration / usages
- `<leader>rf` show refactor quick-list
- `<leader>ca` show code actions
- `<leader>dc` show documentation
- `<leader>tc` close tool windows
- `<leader>]d` next diagnostic
- `<leader>[d` previous diagnostic
- `<leader>di` show diagnostics
- `<leader>pi` preview implementation
- `<leader>pt` preview type
- `<leader>pp` preview params
- `<leader>{0-9}` go to tab

Built-ins:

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
- `<shft> <ctrl> j` join lines
- `<cmd> p` show param signature in function