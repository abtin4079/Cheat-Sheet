# 🧠 Nano Cheatsheet (Complete Beginner → Practical)

---

# 🔹 1. Open Nano

Open a file:

```bash
nano filename.txt
```

If the file does not exist, Nano will create it when you save.

---

# 🔹 2. Understanding the Nano Interface

Nano has 3 main areas:

1. **Top bar** → File name + status  
2. **Middle** → Your text editor  
3. **Bottom** → Shortcut list  

Example bottom shortcuts look like:

```
^G  Help     ^O  Write Out     ^W  Where Is
^K  Cut      ^X  Exit
```

👉 `^` means **Ctrl**

So:
- `^O` = **Ctrl + O**
- `^X` = **Ctrl + X**

---

# 🔹 3. Basic Editing

Just start typing.

Nano is always in “insert mode” — no mode switching like Vim.

Delete:
- `Backspace` → delete left
- `Delete` → delete right

New line:
- `Enter`

---

# 🔹 4. Save & Exit

### Save file:

```text
Ctrl + O
```

Then press:

```text
Enter
```

### Exit nano:

```text
Ctrl + X
```

If you forgot to save:
- It will ask you
- Press `Y` to save
- Press `N` to discard

---

# 🔹 5. Navigation

Move cursor:
- Arrow keys
- `Home` → Start of line
- `End` → End of line
- `Ctrl + _` → Go to line number

Go to line example:

```text
Ctrl + _
Enter line number
Enter
```

---

# 🔹 6. Cut, Copy, Paste

### Cut current line:

```text
Ctrl + K
```

### Paste:

```text
Ctrl + U
```

### Copy text (Mark + Cut trick)

1. Start selection:
```text
Alt + A
```

2. Move with arrow keys

3. Cut selection:
```text
Ctrl + K
```

4. Paste:
```text
Ctrl + U
```

---

# 🔹 7. Search

Search for text:

```text
Ctrl + W
```

Type the word and press:

```text
Enter
```

Search next match:
```text
Alt + W
```

---

# 🔹 8. Replace

Search & replace:

```text
Ctrl + \
```

Steps:
1. Enter search word
2. Enter replacement
3. Confirm with:
   - `Y` → Replace this one
   - `A` → Replace all
   - `N` → Skip

---

# 🔹 9. Select Text (Mark Mode)

Start selection:

```text
Alt + A
```

Move cursor to select text.

Then:
- `Ctrl + K` → Cut
- `Ctrl + U` → Paste

---

# 🔹 10. Helpful Shortcuts

| Shortcut | Action |
|-----------|--------|
| Ctrl + G | Help |
| Ctrl + C | Show cursor position |
| Ctrl + O | Save |
| Ctrl + X | Exit |
| Ctrl + K | Cut line |
| Ctrl + U | Paste |
| Ctrl + W | Search |
| Ctrl + \ | Replace |
| Ctrl + _ | Go to line |
| Alt + U | Undo |
| Alt + E | Redo |

---

# 🔹 11. Emergency Exit

If things feel stuck:

```text
Ctrl + X
```

Then:
- `N` → Exit without saving
- `Y` → Save and exit

---

# 🔥 Core Survival Commands (Memorize These)

```text
Ctrl + O   → Save
Ctrl + X   → Exit
Ctrl + K   → Cut line
Ctrl + U   → Paste
Ctrl + W   → Search
Ctrl + \   → Replace
```

---

# 🚀 Beginner Workflow

```bash
nano file.txt
```

Then:

1. Type your text  
2. Press `Ctrl + O`  
3. Press `Enter`  
4. Press `Ctrl + X`  

Done ✅

---

# 🛠 Optional: Basic Nano Configuration

Nano config file:

```bash
~/.nanorc
```

Example minimal config:

```text
set linenumbers
set mouse
set autoindent
set tabsize 4
set softwrap
```

Save the file and reopen Nano to apply changes.

---

# 🎯 If You Master This Sheet

You can:

- Edit files quickly
- Save safely
- Search and replace
- Cut & paste efficiently
- Navigate large files

Welcome to Nano 😄