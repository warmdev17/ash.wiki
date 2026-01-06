# 📖 Tham khảo lệnh

Tài liệu chi tiết về tất cả các lệnh có trong ASH CLI.

---

## Mục lục

- [ash doctor](#ash-doctor)
- [ash auth](#ash-auth)
  - [ash auth login](#ash-auth-login)
- [ash group](#ash-group)
  - [ash group create](#ash-group-create)
  - [ash group clone](#ash-group-clone)
  - [ash group list](#ash-group-list)
  - [ash group fetch](#ash-group-fetch)
  - [ash group delete](#ash-group-delete)
- [ash subgroup](#ash-subgroup)
  - [ash subgroup create](#ash-subgroup-create)
  - [ash subgroup sync](#ash-subgroup-sync)
- [ash project](#ash-project)
  - [ash project create](#ash-project-create)
  - [ash project sync](#ash-project-sync)
- [ash submit](#ash-submit)

---

## ash doctor

Kiểm tra yêu cầu hệ thống và trạng thái xác thực.

```bash
ash doctor
```

**Chức năng:**
- Kiểm tra Git đã được cài đặt
- Kiểm tra glab CLI đã được cài đặt
- Kiểm tra trạng thái đăng nhập GitLab

**Ví dụ output:**
```
Running system health check...
------------------------------
[PASS] Git found at: /usr/bin/git
[PASS] Glab CLI found at: /usr/bin/glab
[PASS] Glab authentication: Logged in.
------------------------------
System is ready.
```

---

## ash auth

Quản lý xác thực và phiên đăng nhập.

### ash auth login

Xác thực với GitLab sử dụng Personal Access Token (PAT).

```bash
ash auth login -t <token> [flags]
```

**Flags:**

| Flag | Viết tắt | Mặc định | Mô tả |
|------|----------|----------|-------|
| `--token` | `-t` | *(bắt buộc)* | Personal Access Token |
| `--hostname` | | `git.rikkei.edu.vn` | GitLab hostname |
| `--api-host` | | `git.rikkei.edu.vn:443` | API host (host:port) |
| `--api-protocol` | | `https` | Protocol cho API (http/https) |
| `--git-protocol` | `-g` | `https` | Protocol cho Git (ssh/https) |

**Ví dụ:**

```bash
# Đăng nhập với HTTPS
ash auth login -t glpat-xxxxxxxxxxxxxxxxxxxx

# Đăng nhập với SSH
ash auth login -t glpat-xxxxxxxxxxxxxxxxxxxx -g ssh

# Đăng nhập vào GitLab instance khác
ash auth login -t <token> --hostname gitlab.example.com --api-host gitlab.example.com:443
```

---

## ash group

Quản lý GitLab groups (tạo, clone, liệt kê, ...).

### ash group create

Tạo group mới cấp cao nhất (top-level) trên GitLab.

```bash
ash group create "<tên group>"
```

**Ví dụ:**

```bash
ash group create "CNTT2 - Spring 2025"
ash group create "My Organization"
```

**Chức năng:**
1. Tạo group trên GitLab với visibility `public`
2. Tự động cập nhật config local
3. Tạo thư mục local với file `.ash/group.json`

---

### ash group clone

Clone toàn bộ cấu trúc của một group (subgroups + projects).

```bash
ash group clone "<tên group>" [flags]
```

**Flags:**

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--git-proto` | `https` | Protocol để clone (ssh/https) |

**Ví dụ:**

```bash
ash group clone "CNTT2 - Spring 2025"
ash group clone "My Organization" --git-proto ssh
```

**Yêu cầu:** Group phải tồn tại trong config (chạy `ash group fetch` trước).

---

### ash group list

Hiển thị danh sách groups đã lưu trong config.

```bash
ash group list
```

**Ví dụ output:**

```
ID        NAME                    PATH
12345     CNTT2 - Spring 2025     cntt2-spring-2025
12346     My Organization         my-organization
```

**File config:** `~/.config/ash/config.json`

---

### ash group fetch

Fetch danh sách groups bạn sở hữu từ GitLab.

```bash
ash group fetch
```

**Chức năng:**
- Gọi GitLab API để lấy danh sách top-level groups bạn sở hữu
- Lưu vào `~/.config/ash/config.json`

**Ví dụ output:**

```
✓ Saved 3 groups to /home/user/.config/ash/config.json
```

---

### ash group delete

Xóa một group cấp cao nhất khỏi GitLab.

```bash
ash group delete "<tên group>"
```

**Ví dụ:**

```bash
ash group delete "IT103_K25_LeTrungHieu"
```

**Chức năng:**
1. Xóa group trên GitLab thông qua API
2. Xóa group khỏi config local
3. **KHÔNG** xóa thư mục local

> ⚠️ **Cảnh báo:** Hành động này không thể hoàn tác! Tất cả subgroups và projects trong group sẽ bị xóa.

---

## ash subgroup

Quản lý subgroups trong group hiện tại.

### ash subgroup create

Tạo subgroup mới trong group hiện tại.

```bash
ash subgroup create "<tên subgroup>" [flags]
```

**Flags:**

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--dir` | *(tên subgroup)* | Tên thư mục local tùy chỉnh |
| `--visibility` | `public` | Visibility: public/internal/private |

**Yêu cầu:** Phải chạy từ thư mục gốc của group (có file `.ash/group.json`).

**Ví dụ:**

```bash
cd "CNTT2 - Spring 2025"

# Tạo subgroup với tên mặc định
ash subgroup create "Session 1"

# Tạo subgroup với thư mục tùy chỉnh
ash subgroup create "Session 1" --dir S1

# Tạo private subgroup
ash subgroup create "Secret Lab" --visibility private
```

**Chức năng:**
1. Tạo subgroup trên GitLab
2. Tạo thư mục local với file `.ash/subgroup.json`
3. Cập nhật `.ash/group.json` của group cha

---

### ash subgroup sync

Đồng bộ metadata subgroups từ GitLab.

```bash
ash subgroup sync [flags]
```

**Flags:**

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `--with-projects` | `false` | Đồng bộ cả metadata projects |
| `--clean` | `false` | Xóa thư mục local của subgroups đã bị xóa trên GitLab |

**Yêu cầu:** Phải chạy từ thư mục gốc của group.

**Ví dụ:**

```bash
cd "CNTT2 - Spring 2025"

# Sync metadata
ash subgroup sync

# Sync và xóa thư mục của subgroups không còn tồn tại
ash subgroup sync --clean
```

---

## ash project

Quản lý projects trong subgroup hiện tại.

### ash project create

Tạo một hoặc nhiều projects trong subgroup.

```bash
ash project create [tên...] [flags]
```

**Flags:**

| Flag | Viết tắt | Mặc định | Mô tả |
|------|----------|----------|-------|
| `--count` | `-c` | `0` | Số lượng projects (dùng với --prefix) |
| `--prefix` | `-p` | | Tiền tố cho batch creation |
| `--proto` | `-g` | `https` | Protocol để clone (https/ssh) |

**Yêu cầu:** Phải chạy từ thư mục subgroup (có file `.ash/subgroup.json`).

**Ví dụ:**

```bash
cd "CNTT2 - Spring 2025/Session 1"

# Tạo projects theo tên cụ thể
ash project create BaiTap1 BaiTap2 BaiTap3

# Tạo hàng loạt với prefix
ash project create -c 5 -p Lab
# Tạo: Lab1, Lab2, Lab3, Lab4, Lab5

# Tạo với SSH protocol
ash project create BaiTap1 -g ssh
```

**Chức năng:**
1. Tạo projects trên GitLab với visibility `public`
2. Clone projects về thư mục local
3. Cập nhật metadata trong `.ash/subgroup.json`

---

### ash project sync

Đồng bộ tất cả projects (clone mới / pull cập nhật).

```bash
ash project sync
```

**Yêu cầu:** Phải chạy từ thư mục subgroup.

**Chức năng:**
- **Thư mục không tồn tại:** Clone project mới
- **Thư mục đã tồn tại:** Pull cập nhật mới nhất

**Ví dụ output:**

```
Syncing 5 project(s)...
┌──────────┬────────┬─────────┐
│ NAME     │ STATUS │ MESSAGE │
├──────────┼────────┼─────────┤
│ BaiTap1  │ OK     │ Updated │
│ BaiTap2  │ NEW    │ Cloned  │
│ BaiTap3  │ OK     │ Updated │
│ BaiTap4  │ SKIP   │ Not a git repo │
│ BaiTap5  │ ERR    │ Pull failed (Conflict?) │
└──────────┴────────┴─────────┘
```

---

## ash submit

Nộp bài tập (commit và push) cho một hoặc nhiều projects.

```bash
ash submit [thư mục...] [flags]
```

**Flags:**

| Flag | Viết tắt | Mặc định | Mô tả |
|------|----------|----------|-------|
| `--all` | | `false` | Nộp tất cả projects |
| `--message` | `-m` | | Commit message |

**Yêu cầu:** Phải chạy từ thư mục subgroup.

**Ví dụ:**

```bash
cd "CNTT2 - Spring 2025/Session 1"

# Nộp project cụ thể
ash submit BaiTap1

# Nộp nhiều projects
ash submit BaiTap1 BaiTap2 BaiTap3

# Nộp tất cả với message
ash submit --all -m "Hoàn thành bài tập"

# Chế độ tương tác (không có args)
ash submit
# → Hiển thị UI để chọn projects và nhập message
```

**Chức năng:**
1. `git add .` - Stage tất cả thay đổi
2. `git commit -m "<message>"` - Commit với message
3. `git push` - Push lên remote

**Ví dụ output:**

```
Submitting 3 project(s)...
┌──────────┬────────┬───────────┐
│ NAME     │ STATUS │ MESSAGE   │
├──────────┼────────┼───────────┤
│ BaiTap1  │ OK     │ Submitted │
│ BaiTap2  │ OK     │ Submitted │
│ BaiTap3  │ ERR    │ Push failed │
└──────────┴────────┴───────────┘
```

---

## 📁 Cấu trúc file metadata

### ~/.config/ash/config.json

Lưu danh sách groups:

```json
{
  "groups": [
    {"id": 12345, "name": "CNTT2 - Spring 2025", "path": "cntt2-spring-2025"}
  ]
}
```

### .ash/group.json

Metadata của group (trong thư mục group):

```json
{
  "group": {"id": 12345, "path": "cntt2-spring-2025"},
  "subgroup": [
    {"id": 12346, "path": "session-1", "name": "Session 1"}
  ]
}
```

### .ash/subgroup.json

Metadata của subgroup (trong thư mục subgroup):

```json
{
  "group": {"id": 12346, "path": "session-1"},
  "projects": [
    {"id": 12347, "path": "baitap1", "name": "BaiTap1"}
  ]
}
```
