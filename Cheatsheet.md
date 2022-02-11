## Help

- [Finding Action IDs](https://github.com/JetBrains/ideavim#finding-action-ids)
- [Executing Actions](https://github.com/JetBrains/ideavim#executing-actions)
- [Supported Commands](https://github.com/JetBrains/ideavim/blob/master/src/main/java/com/maddyhome/idea/vim/package-info.java)
- [Set Commands](https://github.com/JetBrains/ideavim/wiki/%22set%22-commands)

## Vim

General:

- `.` repeat
- `{0-9} {command}` repeat command n times
- [folding](https://github.com/ibhagwan/vim-cheatsheet#folding)

Movement:

- [movement](https://github.com/ibhagwan/vim-cheatsheet#movement)
- `^` line start
- `$` line end
- `]}` next close brace
- `[{` previous open brace
- `[m` move method up
- `]m` move method down
- `<m-a-[>` code block start
- `<m-a-]>` code block end
- `[c` prev change
- `]c` next change
- `<s-j>` fast scroll down
- `<s-k>` fast down up
- `w` start of next word (use <s> for WORD mode)
- `b` start of current/previous word (use <s> for WORD mode)
- `e` end of current/next word (use <s> for WORD mode)
- `ge` end of previous word (use <s> for WORD mode)

Editing:

- [editing](https://github.com/ibhagwan/vim-cheatsheet#editing)
- `dd` delete line, repeat
- `>` indent right
- `<` indent left
- `A` insert at end of line
- `daw` delete word
- `dap` delete paragraph
- `dw` delete word forward
- `db` delete word back
- `D` delete from cursor to EOL
- `x` delete character
- `<a-s-up>` move line/selection up
- `<a-s-down>` move line/selection down
- `<leader>o` insert line top and bottom

Editing / Text Objects:

- `yi{char}` yank inside
- `di{char}` change inside
- `ci{char}` change inside

Selection:

- `<a-up>` increase selection
- `<a-down>` decrease selection
- `viw` visually select a word
- `o` go to other end of selection

Selection / Text Objects:

- `va{char}` select text object, inc. outside
- `vi{char}` select inside text object

Window Management:

- [files & windows](https://github.com/ibhagwan/vim-cheatsheet#files-and-windows)
- [tabs](https://github.com/ibhagwan/vim-cheatsheet#tabs)
- `zz` set buffer middle to line
- `{num}gt` next buffer/tab
- `{num}gT` previous buffer/tab

Jumping:

- `*` jump between chars under cursor
- `f{char}` jump to next char
- `F{char}` jump to previous char
- `;` repeat previous jump to char forward
- `,` repeat previous jump to char back
- `<C-I> <C-O>` cycle forward/back between known locations

Modes:

- [insert](https://github.com/ibhagwan/vim-cheatsheet#insert-mode)
- [visual](https://github.com/ibhagwan/vim-cheatsheet#visual-mode)
- `R` replace mode
- `v` visual character mode
- `V` visual paragraph mode
- `<C-v>` visual block mode

Modes / Insert:

- `[i] <C-w>` delete back one work
- `[i] <C-u>` delete back to line start

Modes: / Command Line:

- `[c] <C-w>` delete back one word
- `[c] <C-u>` delete back to line start
- `[c] %` all lines in buffer

Commands:

- `:read !{cmd}` print command output to buffer
- `:write !{cmd}` use buffer as input for command
- `:[range]!{cmd}` use range as input for command

Macro:

- `q{char} [changes] @{char}` record and replay changes

WebStorm:

- `<leader>cr` reload config
- `<leader>{0-9}` go to tab
- `<leader>wh` close tool windows

WebStorm / Intellisense:

- `<leader>gd` go to declaration / usages
- `<leader>rf` show refactor quick-list
- `<leader>ca` show code actions
- `<leader>dc` show documentation
- `<leader>pi` preview implementation
- `<leader>pt` preview type
- `<leader>pp` preview params

WebStorm / Diagnostics:

- `<leader>]d` next diagnostic
- `<leader>[d` previous diagnostic
- `<leader>di` show diagnostics

WebStorm / Built-ins:

- `/` find
  - `<cr>` next
  - `<cr-s>` previous
- `<leader>rn` run
- `<leader>te` terminal
- `<leader>sw` switcher
- `<leader>lo` locations

WebStorm / Git:

- `<leader>glc` local changes
- `<leader>gbr` branches
- `<leader>gpl` pull
- `<leader>gcp` compare
- `<leader>gre` revisions
- `<leader>gpr` pull requests
- `<leader>ghs` selection history
- `<leader>ghf` file history
- `<leader>gmn` git menu

## Tips

- Always bind to n/vim native/ecosystem when possible
- Expand/contract text object selection text object/movement commands to 
  - eg: `va{ a{`
  - eg: `va{ b e`
- Use text objects as `{motion}` syntax
  - eg: `c{motion}` -> `ci"` delete inside quote marks