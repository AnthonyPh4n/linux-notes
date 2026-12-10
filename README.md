# Linux Command Line Bootcamp (Colt Steele) — Ghi chú

> Môi trường thực hành: Ubuntu trên **WSL2** (Windows). Thuật ngữ kỹ thuật giữ nguyên tiếng Anh.

## Mục lục

- [Section 1: Giới thiệu khóa học](#section-1-giới-thiệu-khóa-học)
- [Section 2: Operating systems & terminology](#section-2-operating-systems--terminology)
- [Section 3: Command structure basics](#section-3-command-structure-basics)
- [Section 4: Getting help](#section-4-getting-help)
- [Bảng thuật ngữ](#bảng-thuật-ngữ)

---

# Section 1: Giới thiệu khóa học

## 01. Intro

- **Instructor:** Colt Steele, dạy hơn 1 triệu học viên trên Udemy và YouTube.
- Command line thường bị coi là "đáng sợ" nên nhiều người né, nhưng **học càng sớm càng tốt**.
- Mục tiêu: trở thành **command line power user**, kiểm soát hoàn toàn máy tính.
- Thông điệp chính: nhớ chi tiết từng command là quan trọng, nhưng quan trọng hơn là **big picture**:
  1. Có nhiều commands trong "toolbox".
  2. **Tự học được commands mới**.
  3. **Kết hợp (string together) nhiều commands nhỏ** để làm việc lớn hơn.

## 02. Why learn the command line?

| Lý do | Ý chính |
| --- | --- |
| **Control** | Nhiều việc **chỉ làm được bằng CLI**: start servers, quản lý/kill processes, hidden files, databases, permissions |
| **Nhanh hơn** | Learning curve lúc đầu dốc, nhưng gõ phím nhanh hơn click; một dòng lệnh thay nhiều lần click |
| **Automation** | Làm việc lặp lại bằng một dòng lệnh, hoặc **schedule** cho tự chạy |
| **Universality** | Cùng command chạy trên Ubuntu, Mac. Windows cần **WSL** |
| **Cần để đi làm** | Data, DevOps, ML, Sysadmin, cloud… nhiều tools **chỉ có CLI** |
| **High-paying jobs** | Mức phổ thông biết ~50% commands; mức lương cao cần **expert** |

```bash
# Tạo 365 folders (brace expansion)
mkdir day{1..365}

# Liệt kê 10 open files lớn nhất: chain commands bằng pipe |
lsof | sort -k7 -n -r | head -10
```

## 03. Course structure

- Video đầu mỗi section là **"What Actually Matters"**: chia nội dung thành **Critical / Useful / Nice to have**, tải **slides PDF** ở Resources.
- Video cuối section là **Exercise**: intro → solution. Instructions và starter files ở Resources.

```txt
Section X
├── Lecture 1: "What Actually Matters"  → tải slides (PDF)
├── ... các lectures nội dung ...
└── Lecture cuối: Exercise              → instructions + starter files
```

## 04. Lời khuyên: Don't memorize. Just practice.

- Đừng học thuộc commands. **Practice** nhiều thì command hay dùng sẽ tự nhớ.
- Tập trung vào việc **tra cứu được khi cần**: cheat sheet, sticky note, `man`.
- Sau vài tuần mà vẫn không nhớ một command thì nhiều khả năng bạn không dùng nó thường xuyên, nên cũng không cần nhớ.

---

# Section 2: Operating systems & terminology

## 01. The world of operating systems

| Family | Nguồn gốc | Ví dụ |
| --- | --- | --- |
| **Windows family** | **Windows NT** | Windows 7/8/10, Windows Server, Xbox 360 |
| **Unix family** | **AT&T Unix** | macOS, iOS, Android, mọi Linux distro (Ubuntu, Fedora…) |

- Unix family có **common lineage**, nên phần lớn commands trong khóa **chạy trên mọi Unix descendant**.
- Ví dụ: `date` có từ *Version 1 AT&T UNIX* mà vẫn chạy được trên Ubuntu và Mac.

## 02. What is Unix?

- **Unix** ra đời ở **Bell Labs** (bắt đầu khoảng 1969, Version 1 năm 1971). Để lại **multi-user OS**, **hierarchical file system** và nhiều commands.
- **Unix philosophy:** chương trình nhỏ, **modular**, mỗi cái làm tốt một việc, rồi **chain together** như Lego.

|  | True Unix | Unix-like |
| --- | --- | --- |
| Định nghĩa | Được **The Open Group** certify theo **Single UNIX Specification** | Giống Unix nhưng chưa certify |
| Dùng tên "Unix"? | ✅ | ❌ |
| Ví dụ | macOS | Linux |

> Với người dùng, true Unix hay Unix-like **không khác biệt đáng kể**.

## 03. The original Unix manual (1971)

- `cat` (= **concatenate**) có từ 1971 và gần như không đổi.
- `find` từ chỗ manual chỉ có 1 câu đã trở thành command rất phức tạp (khóa học dành 6–7 videos).
- Một số commands đã biến mất (`hup`, paper tapes). Commands **không phải "set in stone"**.

## 04. Where Linux enters the picture

- **Free Software Movement** (thập niên 1980, **Richard Stallman**): "free" là **tự do** (run, copy, distribute, study, change, improve), không phải miễn phí.
- **GNU Project**: xây OS kiểu Unix toàn free software, nhưng **thiếu kernel**.
- **Linus Torvalds** viết **Linux kernel** (1991), kết hợp với GNU tools thành OS hoàn chỉnh (**GNU/Linux**).

```txt
┌──────────────────────────┐
│  Applications (software) │
├──────────────────────────┤
│         KERNEL           │  ← trung gian giữa software và hardware
├──────────────────────────┤
│  Hardware: CPU, Memory   │
└──────────────────────────┘
```

- ⚠️ **Kernel ≠ OS** (như engine ≠ cả chiếc ô tô).
- **Distro** = Linux kernel + GNU tools + package manager (`apt`) + desktop environment. Ví dụ Ubuntu, Fedora.

## 05. Shell, Terminal và Bash

```txt
Bạn gõ → [Terminal] → (Enter) → [Shell: Bash] → [OS] → output in ra terminal
```

|  | Terminal | Shell |
| --- | --- | --- |
| Là gì | App/cửa sổ để gõ và hiển thị | Program diễn giải command và giao cho OS |
| Ví dụ | Windows Terminal, GNOME Terminal | **Bash**, zsh, fish, PowerShell |

- **Shell** bọc quanh kernel như **vỏ ốc**. **Terminal** ngày xưa là thiết bị vật lý.
- **Bash** = **B**ourne **A**gain **SH**ell, kế thừa `sh` của Stephen Bourne, là default trên Linux. Mac từ 2019 dùng **zsh**.
- Kiểm tra shell đang dùng: `echo $SHELL`.

---

# Section 3: Command structure basics

## 01. What Actually Matters

- **Không quan trọng:** bản thân `date` và `cal`/`ncal`. Chúng chỉ là "vehicle" để dạy.
- **Quan trọng:** **command structure**, gồm **arguments**, **options** và **syntax**.

## 02. The prompt

```txt
colt@ubuntu:~$ █
username@hostname:thư-mục-hiện-tại$
```

- Prompt nghĩa là shell **"ready to accept input"**. `~` là home directory, `$` là user thường, `#` là root.
- Gõ sai sẽ báo `command not found`.
- **Không thấy prompt thì đừng gõ command:**
  - Prompt `>` (**continuation prompt**): command chưa xong, ví dụ thiếu dấu `"` đóng. Thoát bằng `Ctrl + C`.
  - Command đang chạy lâu: chờ prompt hiện lại.

```bash
clear    # xóa màn hình
```

## 03. `date`, `cal`/`ncal` và case sensitivity

```bash
date     # Wed Apr 14 11:27:48 AM PDT 2021
cal      # lịch ngang
ncal     # lịch dọc (new calendar)
```

- Commands **case sensitive**: `date` ✅ `Date` ❌.
- **Space** tách command với argument: `dateabc` báo `command not found`, còn `date abc` báo `invalid date`.
- **WSL2:** nếu thiếu `cal`/`ncal` thì chạy `sudo apt install ncal`. Đổi time zone: `sudo timedatectl set-timezone Asia/Ho_Chi_Minh`.

```bash
# Dùng date để đặt tên file theo thời gian (hay dùng trong DE)
pg_dump mydb > backup_$(date +%Y-%m-%d).sql
```

## 04. Arrow keys

| Phím | Tác dụng |
| --- | --- |
| `←` / `→` | Di chuyển cursor để sửa command |
| `↑` / `↓` | Duyệt **command history**. Command trùng liên tiếp chỉ lưu 1 lần |
| `Ctrl + R` | Tìm trong history |
| `Ctrl + A` / `Ctrl + E` | Về đầu / cuối dòng |
| `!!` | Chạy lại command trước (`sudo !!`) |

## 05. Arguments

```txt
command   [options]   [arguments]
```

- **Arguments** (parameters, operands) là giá trị command xử lý, cách nhau bằng space.
- **Thứ tự quan trọng:** `cal 7 1969` ✅, `cal 1999 april` ❌ (*"april" is not a valid year*).
- Argument phổ biến nhất là **file name**.

```bash
echo Hello            # Hello
cal 2021              # lịch cả năm
ncal july 1969        # 2 arguments
sort colors.txt       # sắp xếp các dòng trong file
rm colors.txt         # XÓA VĨNH VIỄN file, không vào Trash
```

| Loại | Ví dụ |
| --- | --- |
| Không dùng argument | `clear` |
| Có hay không đều được | `echo`, `cal` |
| Bắt buộc | `rm` (thiếu sẽ báo `missing operand`) |

💡 `sort` không có file sẽ đứng chờ input từ bàn phím (**standard input**). Nhấn `Ctrl + D` để kết thúc, hoặc `Ctrl + C` để hủy.

## 06. Options

- **Options** bắt đầu bằng `-`, dùng để **thay đổi hành vi** của command. Options cũng **case sensitive** (`-m` ≠ `-M`).

| Command | Ý nghĩa |
| --- | --- |
| `ncal -h` | Tắt highlight ngày hôm nay |
| `ncal -j` | Julian days (đánh số ngày từ 1/1) |
| `ncal -M` | Tuần bắt đầu từ thứ Hai |
| `ncal -3` | Tháng trước, tháng này và tháng sau |
| `sort -r` | Sắp xếp ngược (Z → A) |

- Dùng được nhiều options cùng lúc: `ncal -3 -h`.

## 07. Long-form options

|  | Short option | Long option |
| --- | --- | --- |
| Dạng | `-` + 1 ký tự | `--` + từ |
| Gộp được không? | ✅ `sort -ru` | ❌ `sort --reverse --unique` |
| Phổ biến | Hầu hết | Chỉ một số |

```bash
date -u              # giờ UTC
date --universal     # y hệt -u
date -universal      # ❌ invalid option -- 'n' (1 dash bị hiểu là -u -n -i ...)
sort -u colors.txt   # unique
```

- Long options **self-explanatory**, nên dùng trong **scripts** để người khác dễ đọc.

## 08. Options with values

```bash
ncal -A 2              # thêm 2 tháng sau (After)
ncal -A2               # không space cũng được
ncal -B1 -A1           # = ncal -3
ncal -M -A1 -B1 july 1969
ncal -B1M              # ❌ option nhận giá trị thì đừng gộp chung
```

**Tổng kết command structure:**

```txt
command   -short   --long   -o value   argument1   argument2
  ncal      -M                -B1        july        1969
```

| Quy tắc | Ví dụ |
| --- | --- |
| Short option: 1 dash, gộp được | `sort -ru` |
| Long option: 2 dashes, không gộp được | `sort --reverse --unique` |
| Option có giá trị: có hoặc không space, tách riêng | `ncal -A 2` |
| Case sensitive | `-m` ≠ `-M` |
| Options đặt trước arguments | `ncal -M july 1969` |

---

# Section 4: Getting help

## 01. What Actually Matters

| Mức | Nội dung |
| --- | --- |
| **Critical** | Command **`man`**, hiểu **man pages** và **navigate** trong man page |
| **Useful** | `type`, `which`, `help` |
| **Least important** | 7 manual page sections (không cần nhớ) |

## 02. Giới thiệu man pages

**Công dụng:** mở **man page** (manual page), tức documentation **built-in** của command, ngay trong terminal.

```bash
man ncal    # displays a calendar and the date of Easter
man date    # print or set the system date and time
man echo    # display a line of text
```

- Thấy `ncal -w` mà không biết `-w` làm gì thì đừng đoán, hãy đọc `man ncal`.
- Khi đang xem man page, **prompt biến mất**. Nhấn **`q`** để thoát.

| Phím | Tác dụng |
| --- | --- |
| `q` | Thoát |
| `h` | Xem danh sách phím tắt |
| `↑` / `↓` | Cuộn |

- **WSL2:** nếu `man ls` báo *"This system has been minimized..."* thì chạy `sudo unminimize`.
- Cách tra nhanh hơn: `ls --help`, in thẳng ra terminal và không cần nhấn `q`.

## 03. Navigating man pages

**Công dụng:** di chuyển và tìm kiếm trong một man page dài thay vì chỉ cuộn từng dòng.

| Phím | Tác dụng |
| --- | --- |
| `↑` / `↓` | Lên / xuống **1 dòng** (giữ phím để cuộn liên tục) |
| `Space` hoặc `f` | Xuống **1 trang** (**f**orward) |
| `b` | Lên **1 trang** (**b**ack) |
| `/pattern` + `Enter` | **Tìm** `pattern` từ vị trí hiện tại trở xuống, kết quả được highlight |
| `h` | Mở help screen: danh sách tất cả phím tắt |
| `q` | Thoát |

- "1 trang" = lượng nội dung vừa khung cửa sổ. Cửa sổ terminal càng thấp thì mỗi trang càng ngắn.
- Man page thực ra được hiển thị bằng program **`less`** (sẽ học sau), nên các phím tắt này là phím tắt của `less`.

**Ví dụ: tìm option `-w` của `ncal`**

```bash
man ncal
# gõ /-w rồi Enter → highlight: "-w  Print the number of the week below each week column."
# nhấn q để thoát
ncal -w     # hiện số thứ tự tuần trong năm bên dưới mỗi cột tuần
```

> **Main takeaway:** với man page dài, dùng **`Space`/`b`** để lật trang và **`/` để search** thay vì cuộn từng dòng. Đây chính là cách tự tìm hiểu một option lạ.

💡 Phím tắt hữu ích thêm (cũng là của `less`):

| Phím | Tác dụng |
| --- | --- |
| `n` / `N` | Đến kết quả search **tiếp theo** / **trước đó** |
| `g` / `G` | Về **đầu** / **cuối** document |
| `?pattern` | Search **ngược lên** trên |

<!-- Bài tiếp theo: đọc hiểu SYNOPSIS trong man page -->

---
## 04. Đọc hiểu man page và SYNOPSIS

**Cấu trúc chuẩn của một man page:**

| Phần | Nội dung |
| --- | --- |
| **NAME** | Tên command + 1 câu mô tả (ví dụ `cal, ncal – displays a calendar...`) |
| **SYNOPSIS** | **Syntax** của command: options nào, arguments nào, cái nào bắt buộc |
| **DESCRIPTION** | Giải thích từng option |
| Cuối trang | History, authors, bugs… (ít quan trọng) |

> Những gì cần thường nằm ở **đầu trang** (NAME, SYNOPSIS, DESCRIPTION).

**Quy ước đọc SYNOPSIS:**

| Ký hiệu | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `[ ]` | **Optional**: không bắt buộc | `[-h]` |
| Không có `[ ]` | **Bắt buộc** | `source` trong `cp` |
| `...` | **Một hoặc nhiều** cái phía trước | `[STRING]...` |
| `[-3hjy]` | Nhiều short options **gộp chung** cho gọn, dùng cái nào cũng được | `ncal -3`, `ncal -h` |
| `[-A number]` | Option **cần giá trị** đi kèm, nên viết tách riêng | `ncal -A 2` |

**Ví dụ 1: `ncal`**

```txt
ncal [-3hjJpwy] [-A number] [-B number] [-d yyyy-mm] [[month] year]
```

- Chỉ `ncal` là bắt buộc, còn lại đều optional.
- `-A`, `-B` cần một **số**. `-d` cần ngày dạng `yyyy-mm`, dùng làm "ngày hiện tại".

```bash
ncal -d 1969-07    # lịch tháng 7/1969
ncal 2003          # truyền thẳng năm, không cần option
```

**Ví dụ 2: `echo`**

```txt
echo [SHORT-OPTION]... [STRING]...
```

- Tất cả optional, nên chạy `echo` không có gì vẫn được (in ra dòng trống).
- `...` nghĩa là được truyền **một hoặc nhiều** string: `echo Hello world you cutie pie` gồm 5 strings.

**Ví dụ 3: `cp` (copy), command có argument bắt buộc**

```txt
cp [OPTION]... SOURCE DEST
```

- Options optional, nhưng **`SOURCE` và `DEST` bắt buộc**: phải biết copy **cái gì** và copy **tới đâu**.

> **Main takeaway:** trong SYNOPSIS, `[ ]` là optional, không có ngoặc là bắt buộc, `...` là một hoặc nhiều. Gặp option lạ thì đọc SYNOPSIS trước, rồi `/` search option đó trong DESCRIPTION.

💡 Video chưa nói:
- `cp [OPTION]... SOURCE... DIRECTORY` (có trong `man cp`): copy **nhiều file** vào một thư mục.
- `a|b` trong SYNOPSIS nghĩa là **chọn một trong hai**.
- Chữ IN HOA như `SOURCE`, `FILE` là **chỗ thay bằng giá trị thật**, không gõ nguyên chữ đó.

**Câu hỏi phỏng vấn có thể gặp:** đọc dòng `tar [-]A --catenate --concatenate | c --create ... [OPTIONS] [FILE...]` thì phần nào là bắt buộc?
## 05. Các section của man pages

**Công dụng:** man pages không chỉ có user commands. Manual được chia thành nhiều **section**, và commands (section 1) chỉ là một phần.

**Các section** (xem bằng `man man`, kéo xuống):

| Section | Nội dung | Ví dụ |
| --- | --- | --- |
| **1** | **Executable programs / shell commands** (dùng nhiều nhất) | `date`, `cal`, `passwd` |
| 2 | System calls (hàm do kernel cung cấp) | `open`, `read` |
| 3 | Library calls (hàm thư viện C) | `printf` |
| 4 | Special files (thường nằm trong `/dev`) | `null` |
| **5** | **File formats và conventions** | `/etc/passwd`, `crontab` |
| 6 | Games | |
| 7 | Miscellaneous (conventions, overview) | `man(7)` |
| 8 | System administration commands (thường cần root) | `useradd` |
| 9 | Kernel routines (non-standard) | |

> Video nói có 8 section, nhưng `man man` trên Ubuntu liệt kê **9**. Section 9 là non-standard nên thường không được tính.

**1. Search man pages bằng keyword: `man -k`**

```bash
man -k dog          # tìm keyword trong tên và short description của mọi page
man -k passwd       # trả về nhiều kết quả, mỗi kết quả kèm số section
```

Kết quả có dạng `passwd (1)`, `passwd (5)`: số trong ngoặc là **section**.

**2. Một tên có thể nằm ở nhiều section**

Muốn xem đúng section nào thì truyền số section vào **trước** tên page:

```bash
man passwd       # mặc định: section 1, tức command đổi password
man 1 passwd     # giống lệnh trên
man 5 passwd     # file /etc/passwd: format của file chứa user account info

man 1 printf     # command printf trong shell
man 3 printf     # hàm printf() của C
```

> Nếu không ghi số, `man` mở section **xuất hiện đầu tiên** (thường là section 1).

> **Main takeaway:** gần như lúc nào cũng dùng section 1. Nhớ cú pháp `man <số> <tên>` cho các trường hợp trùng tên, và `man -k` khi không nhớ tên command.

💡 Video chưa nói:
- `man -k` tương đương với command `apropos`.
- `man -f passwd` (tương đương `whatis passwd`) cho biết **tên đó có trong những section nào**, kèm mô tả một dòng.
- Trong tài liệu, cách viết `passwd(5)` hay `printf(3)` nghĩa là "page `passwd` ở section 5".
- Video dùng Ctrl+D để thoát `passwd`. Cách quen thuộc hơn để dừng một command đang chạy là **Ctrl+C**. Ctrl+D gửi EOF (hết input), nên chỉ thoát được khi chương trình đang chờ input.
- **Liên quan DE:** `man 5 crontab` giải thích format lịch `* * * * *`, cũng là cú pháp `schedule` trong Airflow.

**Câu hỏi phỏng vấn có thể gặp:** `man passwd` và `man 5 passwd` khác nhau thế nào? Làm sao tìm một command khi chỉ nhớ nó dùng để làm gì?
## 06. `type` và `which`

**Công dụng:** biết một command **thuộc loại nào** và **nằm ở đâu**. Điều này quan trọng vì không phải command nào cũng có man page (bài sau).

**4 loại command:**

| Loại | Là gì | Ví dụ |
| --- | --- | --- |
| **Executable program** | File binary đã compile, thường nằm trong folder có chữ `bin` (`/usr/bin`, `/bin`) | `clear`, `mkdir` |
| **Shell builtin** | Có sẵn **bên trong shell** (Bash), không phải file riêng | `cd`, `echo`, `type` |
| **Shell function** | Hàm viết bằng shell script, được load vào shell | |
| **Alias** | Tên tắt do mình đặt cho một command khác | `alias cow='echo moo silly'` |

**1. `type`: command này thuộc loại gì?**

```bash
type clear    # clear is hashed (/usr/bin/clear)  → executable
type mkdir    # mkdir is /usr/bin/mkdir           → executable
type cd       # cd is a shell builtin             → builtin
type cow      # cow is aliased to `echo moo silly` → alias
```

> "hashed" nghĩa là Bash đã **cache đường dẫn** của command để lần sau khỏi tìm lại. Không cần quan tâm.

**2. `which`: file của command nằm ở đâu?**

```bash
which clear   # /usr/bin/clear
which mkdir   # /usr/bin/mkdir
```

`which` chỉ tìm **executable file** trong `PATH`. Builtin và alias không phải file, nên `which cd` không trả về gì.

> **Main takeaway:** `type` cho biết **loại** command (executable / builtin / function / alias). `which` cho biết **đường dẫn file** của executable.

💡 Video chưa nói:
- `type -a <command>` liệt kê **tất cả** định nghĩa của tên đó (ví dụ `echo` vừa là builtin vừa có file `/usr/bin/echo`). Builtin được ưu tiên chạy trước.
- Builtin **không có man page riêng**. Dùng `help cd` để xem (đây là nội dung bài sau).
- Trong script, `command -v <tên>` được dùng thay `which`, vì nó là builtin, chạy được trên mọi shell POSIX.
- Video nói `mkdir` là "executable script". Thực ra nó là **compiled binary**, không phải script.
- **Liên quan DE:** `which python` / `which pip` giúp kiểm tra đang dùng Python của **virtualenv** hay của system. Đây là lỗi hay gặp khi chạy Airflow, dbt hoặc trong Docker (cài package xong vẫn `ModuleNotFoundError`).

**Câu hỏi phỏng vấn có thể gặp:** tại sao `which cd` không trả về gì? `type` và `which` khác nhau thế nào? Khi gõ một command, shell tìm nó theo thứ tự nào (alias → function → builtin → `PATH`)?
## 07. `help`: xem help của shell builtin

**Công dụng:** shell builtin thường **không có man page**, nên dùng `help` thay cho `man`.

**1. Builtin thường không có man page**

```bash
type cd       # cd is a shell builtin
man cd        # No manual entry for cd
help cd       # ✅ in ra cách dùng và các options của cd
```

**2. `help` khác `man` thế nào**

| | `man` | `help` |
| --- | --- | --- |
| Dùng cho | Executable programs (và nhiều thứ khác) | **Shell builtins** |
| Hiển thị | Mở trong `less` (scroll, `/search`, `q`) | **In thẳng ra terminal**, phải tự scroll lên |

**3. Không phải quy tắc tuyệt đối**

Có builtin **vẫn có man page** (ví dụ `pwd`, `echo`). Lý do là chúng vừa là builtin, vừa có bản executable trong `/usr/bin`. Những builtin này cũng có `help`.

```bash
type export   # export is a shell builtin
man export    # No manual entry for export
help export   # ✅
```

> **Main takeaway** (cho cả Section 4): muốn tìm hiểu một command thì chạy `man <command>` trước. Nếu không có thì chạy `help <command>`, rồi **đọc kỹ** phần SYNOPSIS và DESCRIPTION.

💡 Video chưa nói:
- Output của `help` dài thì pipe qua `less` để scroll và search như man: `help cd | less`.
- `help` không kèm argument sẽ liệt kê **tất cả builtin** của Bash.
- `help -d cd` chỉ in mô tả một dòng.
- Tất cả builtin đều được mô tả trong `man bash` (rất dài). Bạn có thể `/` search tên builtin trong đó.
- **Liên quan DE:** `export` dùng để set **environment variable**, ví dụ `export AIRFLOW_HOME=~/airflow` hoặc `export DBT_PROFILES_DIR=.`. Airflow, dbt, Docker và CI (GitHub Actions) đều đọc config và secret qua environment variable, nên nên đọc kỹ `help export`.

**Câu hỏi phỏng vấn có thể gặp:** tại sao `man cd` báo "No manual entry"? `cd` có thể là một executable file được không? *(Không. Một chương trình riêng chạy trong process con, nên không đổi được thư mục hiện tại của shell cha. Vì vậy
## 08. Exercise: Getting Help

**Mục tiêu:** tự tìm hiểu command bằng `man` / `type`, **không Google**.

**1. `whoami`: in username đang đăng nhập**

```bash
man whoami
# NAME: whoami - print effective user ID
# SYNOPSIS: whoami [OPTION]...   → chỉ có options optional, chạy trơn là được
whoami        # anthony (username của bạn)
```

> Câu mô tả một dòng ở NAME đôi khi khó hiểu. Đọc tiếp phần **DESCRIPTION**: "print the user name associated with the current effective user ID".

**2. `who`: ai đang đăng nhập vào hệ thống**

```bash
man who       # show who is logged on
who           # liệt kê các user đang logged in
who -b        # ✅ time of last system boot
```

- `whoami` chỉ in **user hiện tại**. `who` in **tất cả user đang logged in** và có nhiều option hơn.
- `-a` (`--all`) tương đương `-b -d --login -p -r -t -T -u` gộp lại, nên in quá nhiều. Option cần tìm là **`-b`**.

**3. `echo` và `date` thuộc loại command nào?**

`man` không cho biết loại, nên dùng `type`:

```bash
type echo     # echo is a shell builtin
type date     # date is hashed (/usr/bin/date)  → executable binary
```

> **Main takeaway:** quy trình tự học một command là: `man <cmd>` → đọc NAME, DESCRIPTION, SYNOPSIS → tìm option cần dùng → chạy thử. Muốn biết command là loại gì thì dùng `type`.

💡 Video chưa nói:
- **Trên WSL**, `who` và `who -b` có thể **không in gì**. Lý do là WSL không ghi login vào file `/var/run/utmp` như máy Linux thật. Muốn xem thời điểm boot thì dùng `uptime -s` (hoặc `uptime -p` để xem đã chạy được bao lâu).
- `--help` và `--version` gần như command nào cũng có. `whoami --help` là cách xem nhanh mà không cần mở man page.
- `date` hiện "hashed" chỉ khi bạn đã chạy nó trước đó trong phiên shell. Nếu chưa chạy, output sẽ là `date is /usr/bin/date`.
- **Liên quan DE:** `whoami` hay được dùng trong **Docker container** và **Airflow worker** để kiểm tra process đang chạy bằng user nào (root hay `airflow`). Đây là nguyên nhân phổ biến của lỗi `Permission denied` khi ghi file hoặc mount volume.

**Câu hỏi phỏng vấn có thể gặp:** `whoami` và `who` khác nhau thế nào? Tại sao container không nên chạy bằng root?
# Bảng thuật ngữ

## Thuật ngữ

| Thuật ngữ | Giải thích | Ví dụ |
| --- | --- | --- |
| **Command line / CLI** | Cách điều khiển máy bằng gõ lệnh văn bản |  |
| **GUI** | Giao diện đồ họa (click chuột, cửa sổ), ngược lại với CLI |  |
| **Terminal** | App/cửa sổ để gõ command và xem output | Windows Terminal |
| **Shell** | Program chạy trong terminal: đọc command, diễn giải rồi giao cho OS thực thi | Bash, zsh |
| **Bash** | Bourne Again SHell, shell mặc định trên Linux | `echo $SHELL` |
| **Prompt** | Dòng báo shell sẵn sàng nhận input | `an@PC:~$` |
| **Continuation prompt** | Prompt `>` khi command chưa gõ xong (ví dụ thiếu `"` đóng) | Thoát bằng `Ctrl + C` |
| **Username** | Tài khoản đang đăng nhập, phần trước `@` trong prompt | `an` |
| **Hostname** | Tên máy, phần sau `@` trong prompt | `PC` |
| **Root** | User có toàn quyền, prompt kết thúc bằng `#` |  |
| **Command** | Tên chương trình muốn chạy | `date` |
| **Input** | Những gì bạn gõ vào terminal |  |
| **Output** | Kết quả command in ra | `Thu Nov 26 ...` |
| **Argument / Parameter** | Giá trị truyền vào command, cách nhau bằng space | `cal 12 2026` |
| **Option / Flag** | Tùy chọn thay đổi cách command chạy, bắt đầu bằng `-` hoặc `--` | `ls -l` |
| **Syntax** | Quy tắc viết command | `command -options arguments` |
| **Case sensitive** | Phân biệt chữ hoa/thường | `date` ✅ `Date` ❌ |
| **command not found** | Lỗi khi shell không tìm thấy command khớp | Gõ sai tên |
| **Manual / man page** | Tài liệu hướng dẫn tích hợp của command | `man date` |
| **Script** | File chứa nhiều commands chạy tự động | `backup.sh` |
| **Process** | Chương trình đang chạy |  |
| **Chain commands** | Nối nhiều commands để làm việc lớn hơn | dùng `\|` |
| **Kernel** | Lõi OS, trung gian giữa software và hardware | Linux kernel |
| **Distro** | Linux kernel + GNU tools + package manager | Ubuntu, Fedora |
| **Directory** | Thư mục (folder) |  |
| **Path** | Đường dẫn tới file/folder | `/home/an/data.csv` |
| **Home directory** | Thư mục riêng của user | `~` |
| **Hidden file** | File có tên bắt đầu bằng `.` | `.bashrc` |
| **Permissions** | Quyền read / write / execute | `chmod` |

## Ký hiệu

| Ký hiệu | Ý nghĩa |
| --- | --- |
| `~` | Home directory |
| `/` | Thư mục gốc (root), và dấu phân cách trong path |
| `.` | Thư mục hiện tại |
| `..` | Thư mục cha |
| `$` | Cuối prompt của user thường; cũng dùng để gọi biến (`$SHELL`) |
| `#` | Cuối prompt của root; dấu comment trong script |
| `\|` | Pipe: output của command trước thành input của command sau |
| `>` | Ghi output vào file (ghi đè) |
| `>>` | Ghi nối vào cuối file |
| `*` | Wildcard: khớp mọi ký tự (`*.csv`) |
| `" "` | Gom nhiều từ thành một argument |
| `-` / `--` | Option ngắn / option dài |

## Commands và phím tắt đã học

| Command / phím tắt | Tác dụng |
| --- | --- |
| `clear` | Xóa màn hình |
| `date` | Ngày giờ hiện tại (`-u` / `--universal`: giờ UTC) |
| `cal` | Lịch tháng (ngang) |
| `ncal` | Lịch tháng (dọc). Options: `-h -j -M -3 -A -B` |
| `echo` | In lại text |
| `sort` | Sắp xếp các dòng (`-r`, `-u`) |
| `rm` | Xóa file vĩnh viễn |
| `man <command>` | Xem manual |
| `Space` / `b` (trong man page) | Lật xuống / lên 1 trang |
| `/pattern` (trong man page) | Tìm kiếm, `n` để đến kết quả tiếp theo |
| `ncal -w` | Hiện số thứ tự tuần |
| `Ctrl + C` | Hủy command đang chạy |
| `Ctrl + L` | Clear màn hình |
| `↑` / `↓` | Gọi lại command cũ |
| `Tab` | Tự hoàn thành tên command / file |
