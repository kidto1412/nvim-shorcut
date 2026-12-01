# Neovim Shortcut Reference

Dokumentasi pintasan keyboard (keymaps) untuk konfigurasi Neovim lokal (`~/.config/nvim/lua/fahriz/`).

- **Leader Key**: `<Space>` (Spasi)

---

## 1. General & Navigation
Konfigurasi: `lua/fahriz/core/keymaps.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `jk` | Insert | Keluar ke Normal mode (`<ESC>`) |
| `<leader>nh` | Normal | Clear search highlights (`:nohl`) |
| `<leader>+` | Normal | Increment angka di bawah kursor |
| `<leader>-` | Normal | Decrement angka di bawah kursor |
| `Ctrl + s` | Normal / Insert / Visual | Simpan file (`:w`) |
| `Ctrl + z` | Normal / Insert | Undo |
| `Ctrl + y` | Normal / Insert | Redo |
| `Ctrl + h` | Normal | Pindah ke split window sebelah kiri (arah nvim-tree) |
| `Ctrl + l` | Normal | Pindah ke split window sebelah kanan (arah file editor) |

---

## 2. Window & Tab Management
Konfigurasi: `lua/fahriz/core/keymaps.lua` & `lua/fahriz/plugins/vim-maximizer.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `<leader>sv` | Normal | Split window secara vertikal |
| `<leader>sh` | Normal | Split window secara horizontal |
| `<leader>se` | Normal | Samakan ukuran lebar & tinggi semua split window |
| `<leader>sx` | Normal | Tutup split window saat ini |
| `<leader>sm` | Normal | Toggle maximize/minimize split window aktif (vim-maximizer) |
| `<leader>to` | Normal | Buka tab baru |
| `<leader>tx` | Normal | Tutup tab aktif |
| `<leader>tn` | Normal | Pindah ke tab berikutnya |
| `<leader>tp` | Normal | Pindah ke tab sebelumnya |
| `<leader>tf` | Normal | Pindahkan / buka buffer aktif di tab baru |

---

## 3. File Explorer (Nvim-Tree)
Konfigurasi: `lua/fahriz/plugins/nvim-tree.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `<leader>ee` | Normal | Toggle file explorer tree |
| `<leader>ef` | Normal | Toggle file explorer dan fokus pada file yang sedang aktif |
| `<leader>ec` | Normal | Collapse folder tree explorer |
| `<leader>er` | Normal | Refresh file explorer |

---

## 4. Fuzzy Search & Navigation (Telescope)
Konfigurasi: `lua/fahriz/plugins/telescope.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `<leader>ff` | Normal | Fuzzy find file di working directory |
| `<leader>fs` | Normal | Live grep pencarian teks di working directory |
| `<leader>fc` | Normal | Cari kata di bawah kursor di seluruh working directory |
| `<leader>fr` | Normal | Cari riwayat file yang baru saja dibuka (recent files) |
| `<leader>/` | Normal | Fuzzy search teks di dalam buffer aktif |

---

## 5. LSP & Diagnostics
Konfigurasi: `lua/fahriz/plugins/lsp/lspconfig.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `gd` | Normal | Lompat ke definisi (via Telescope) |
| `gD` | Normal | Lompat ke deklarasi |
| `gR` | Normal | Lihat semua referensi symbol (via Telescope) |
| `gi` | Normal | Lompat ke implementasi interface/class (via Telescope) |
| `gt` | Normal | Lompat ke type definition (via Telescope) |
| `K` | Normal | Tampilkan dokumentasi hover |
| `<leader>ca` | Normal / Visual | Code actions |
| `<leader>rn` | Normal | Smart rename symbol |
| `<leader>d` | Normal | Tampilkan floating window diagnostic baris saat ini |
| `<leader>D` | Normal | Tampilkan daftar diagnostics buffer saat ini di Telescope |
| `[d` | Normal | Lompat ke diagnostic sebelumnya |
| `]d` | Normal | Lompat ke diagnostic berikutnya |
| `<leader>rs` | Normal | Restart LSP server (`:LspRestart`) |

---

## 6. Trouble Diagnostics & Quickfix
Konfigurasi: `lua/fahriz/plugins/trouble.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `<leader>xx` | Normal | Toggle panel Trouble |
| `<leader>xw` | Normal | Buka diagnostics seluruh workspace |
| `<leader>xd` | Normal | Buka diagnostics file aktif |
| `<leader>xq` | Normal | Buka quickfix list di Trouble |
| `<leader>xl` | Normal | Buka location list di Trouble |
| `<leader>xt` | Normal | Buka daftar TODO comments di Trouble |

---

## 7. Git Integration (Gitsigns)
Konfigurasi: `lua/fahriz/plugins/gitsins.lua`

| Shortcut | Mode | Deskripsi |
| :--- | :--- | :--- |
| `]h` | Normal | Lompat ke git hunk berikutnya |
| `[h` | Normal | Lompat ke git hunk sebelumnya |
| `<leader>hs` | Normal / Visual | Stage hunk saat ini / terpilih |
| `<leader>hr` | Normal / Visual | Reset hunk saat ini / terpilih |
| `<leader>hS` | Normal | Stage seluruh buffer |
| `<leader>hR` | Normal | Reset seluruh buffer |
| `<leader>hu` | Normal | Undo stage hunk |
| `<leader>hp` | Normal | Preview git hunk floating window |
| `<leader>hb` | Normal | Blame line lengkap |
| `<leader>hB` | Normal | Toggle inline blame pada baris kursor |
| `<leader>hd` | Normal | Diff status buffer saat ini |

---

## 8. Formatting, Linting, Session & Editing
Konfigurasi: `lua/fahriz/plugins/`

| Shortcut | Mode | Plugin | Deskripsi |
| :--- | :--- | :--- | :--- |
| `<leader>mp` | Normal / Visual | conform.nvim | Format buffer atau seleksi baris |
| `<leader>l` | Normal | nvim-lint | Trigger linter secara manual |
| `<leader>wr` | Normal | auto-session | Restore session untuk direktori aktif |
| `<leader>ws` | Normal | auto-session | Save session untuk direktori aktif |
| `]t` | Normal | todo-comments | Lompat ke komentar `TODO`/`FIXME` berikutnya |
| `[t` | Normal | todo-comments | Lompat ke komentar `TODO`/`FIXME` sebelumnya |
| `s{motion}` | Normal | substitute.nvim | Ganti teks target motion dengan isi register |
| `ss` | Normal | substitute.nvim | Ganti seluruh baris dengan isi register |
| `S` | Normal | substitute.nvim | Ganti sampai akhir baris dengan isi register |
| `s` | Visual | substitute.nvim | Ganti teks terpilih visual dengan isi register |
| `<C-space>` | Normal | treesitter | Inisiasi / expand seleksi syntax tree |
| `<bs>` | Normal | treesitter | Kurangi (shrink) seleksi syntax tree |
