# 🧠 Vim Cheatsheet (Complete Beginner → Practical)

---

# 🔹 1. Open Vim

Open a file:

```bash
vim filename.txt
```

Open Vim tutorial:

```bash
vimtutor
```

---

# 🔹 2. Vim Modes (VERY IMPORTANT)

| Mode | Purpose |
|------|---------|
| Normal Mode | Navigation & commands |
| Insert Mode | Typing |
| Visual Mode | Selecting text |
| Command Mode | Save / quit / advanced |

👉 You start in **Normal Mode**

If confused at any time:

```vim
Esc
```

---

# 🔹 3. Insert Mode (Start Typing)

From Normal Mode:

| Key | Action |
|------|--------|
| i | Insert at cursor |
| a | Insert after cursor |
| o | New line below |
| O | New line above |

Exit Insert Mode:

```vim
Esc
```

---

# 🔹 4. Save & Quit

From Normal Mode:

| Command | Action |
|----------|--------|
| :w | Save |
| :q | Quit |
| :wq | Save & quit |
| :q! | Quit without saving |

Example:

```vim
Esc
:wq
Enter
```

---

# 🔹 5. Basic Movement (Normal Mode)

| Key | Move |
|------|------|
| h | Left |
| j | Down |
| k | Up |
| l | Right |

---

# 🔹 6. Faster Navigation

| Command | Meaning |
|----------|---------|
| w | Next word |
| b | Previous word |
| 0 | Beginning of line |
| $ | End of line |
| gg | Top of file |
| G | Bottom of file |
| :10 | Go to line 10 |

---

# 🔹 7. Delete Commands

| Command | Action |
|----------|--------|
| x | Delete character |
| dd | Delete current line |
| 3dd | Delete 3 lines |
| dw | Delete word |
| d$ | Delete to end of line |
| :15d | Delete line 15 |
| :10,20d | Delete lines 10–20 |

---

# 🔹 8. Select & Delete (Visual Mode)

Select characters:

```vim
v
```

Select entire line:

```vim
V
```

Move selection:

```vim
j
k
```

Delete selection:

```vim
d
```

---

# 🔹 9. Copy & Paste

| Command | Action |
|----------|--------|
| yy | Copy line |
| p | Paste below |
| P | Paste above |

---

# 🔹 10. Search

Search for a word:

```vim
/word
```

After pressing Enter:

- `n` → Next match  
- `N` → Previous match  

---

# 🔹 11. Undo / Redo

| Command | Action |
|----------|--------|
| u | Undo |
| Ctrl + r | Redo |

---

# 🔹 12. Quick Delete Examples

Delete current line:

```vim
dd
```

Delete 5 lines:

```vim
5dd
```

Delete line 20:

```vim
:20d
```

---

# 🔹 13. Emergency Exit

Quit without saving:

```vim
Esc
:q!
Enter
```

---

# 🔹 14. Beginner Workflow

```bash
vim file.txt
```

Inside Vim:

```vim
i
(type your text)
Esc
:wq
Enter
```

---

# 🔥 Core Survival Commands (Memorize These)

```vim
i        → insert
Esc      → normal mode
dd       → delete line
yy       → copy line
p        → paste
:wq      → save & quit
:q!      → quit without saving
u        → undo
```

---

# 🚀 If You Master This Sheet

You can:

- Edit files confidently  
- Delete lines fast  
- Navigate quickly  
- Recover mistakes  
- Exit safely  

Welcome to Vim 😎

---

# 🛠 Vimrc Starter (Python + TypeScript)

```vim
" ==========================================
" Vimrc starter for Python + TypeScript
" ==========================================

set nocompatible
filetype plugin indent on
syntax on

" --- UI ---
set number
set relativenumber
set cursorline
set signcolumn=yes
set colorcolumn=100
set laststatus=2
set showcmd
set wrap
set linebreak

" --- Search ---
set ignorecase
set smartcase
set incsearch
set hlsearch

" --- Tabs/indent defaults (override per filetype below) ---
set expandtab
set shiftwidth=4
set tabstop=4
set softtabstop=4
set smartindent
set autoindent

" --- Editing ---
set hidden
set backspace=indent,eol,start
set clipboard=unnamedplus
set undofile
set undodir=~/.vim/undodir
set updatetime=300
set timeoutlen=500

" --- Splits ---
set splitright
set splitbelow

" --- Wildmenu / command completion ---
set wildmenu
set wildmode=longest:full,full

" --- Visible whitespace toggle (default off) ---
set nolist
set listchars=tab:»·,trail:·,extends:›,precedes:‹,nbsp:␣

let mapleader=" "

" Quick save / quit
nnoremap <leader>w :w<CR>
nnoremap <leader>q :q<CR>

" Clear search highlight
nnoremap <leader>h :nohlsearch<CR>

" Toggle visible whitespace
nnoremap <leader>lw :set list!<CR>

" Better window navigation
nnoremap <C-h> <C-w>h
nnoremap <C-j> <C-w>j
nnoremap <C-k> <C-w>k
nnoremap <C-l> <C-w>l

" Keep selection when indenting
vnoremap < <gv
vnoremap > >gv

" Move selected lines up/down
vnoremap J :m '>+1<CR>gv=gv
vnoremap K :m '<-2<CR>gv=gv

" Replace selection without overwriting unnamed register
vnoremap p "_dP

" Use very-magic regex by default
nnoremap / /\v
vnoremap / /\v

" Trim trailing whitespace on save
augroup TrimWhitespace
  autocmd!
  autocmd BufWritePre * %s/\s\+$//e
augroup END

" ------------------------------------------
" Filetype-specific settings
" ------------------------------------------
augroup FtIndent
  autocmd!
  " Python: 4 spaces
  autocmd FileType python setlocal shiftwidth=4 tabstop=4 softtabstop=4 expandtab
  " TypeScript/JavaScript/JSON: 2 spaces
  autocmd FileType typescript,typescriptreact,javascript,javascriptreact,json setlocal shiftwidth=2 tabstop=2 softtabstop=2 expandtab
augroup END

" ------------------------------------------
" Handy file navigation
" ------------------------------------------
nnoremap <leader>ev :e $MYVIMRC<CR>
nnoremap <leader>sv :source $MYVIMRC<CR>
```