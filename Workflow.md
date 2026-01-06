# 🎯 Quy trình làm việc

Hướng dẫn từng bước sử dụng ASH cho các tình huống phổ biến.

---

## Mục lục

- [Tình huống 1: Giảng viên tạo khóa học mới](#tình-huống-1-giảng-viên-tạo-khóa-học-mới)
- [Tình huống 2: Sinh viên clone khóa học đã có](#tình-huống-2-sinh-viên-clone-khóa-học-đã-có)
- [Tình huống 3: Tạo và nộp bài tập hàng ngày](#tình-huống-3-tạo-và-nộp-bài-tập-hàng-ngày)
- [Tình huống 4: Đồng bộ workspace](#tình-huống-4-đồng-bộ-workspace)

---

## Tình huống 1: Giảng viên tạo khóa học mới

Bạn là giảng viên và muốn tạo cấu trúc cho một khóa học mới trên GitLab.

### Bước 1: Thiết lập ban đầu (chỉ làm 1 lần)

```bash
# Kiểm tra hệ thống
ash doctor

# Đăng nhập với token
ash auth login -t glpat-xxxxxxxxxxxxxxxxxxxx
```

### Bước 2: Tạo Group cho khóa học

```bash
# Tạo group mới
ash group create "CNTT2 - Spring 2025"

# Terminal sẽ chuyển vào thư mục được tạo
cd "CNTT2 - Spring 2025"
```

**Cấu trúc được tạo:**
```
CNTT2 - Spring 2025/
└── .ash/
    └── group.json
```

### Bước 3: Tạo các Session (Subgroups)

```bash
# Từ thư mục group
ash subgroup create "Session 1"
ash subgroup create "Session 2"
ash subgroup create "Session 3"
```

**Cấu trúc sau khi tạo:**
```
CNTT2 - Spring 2025/
├── .ash/
│   └── group.json
├── Session 1/
│   └── .ash/
│       └── subgroup.json
├── Session 2/
│   └── .ash/
│       └── subgroup.json
└── Session 3/
    └── .ash/
        └── subgroup.json
```

### Bước 4: Tạo Projects cho từng Session

```bash
# Vào Session 1
cd "Session 1"

# Tạo 5 bài tập với prefix
ash project create -c 5 -p BaiTap

# Hoặc tạo theo tên cụ thể
ash project create "Hello World" "Fibonacci" "Calculator"
```

**Cấu trúc cuối cùng:**
```
CNTT2 - Spring 2025/
├── Session 1/
│   ├── .ash/
│   │   └── subgroup.json
│   ├── BaiTap1/
│   ├── BaiTap2/
│   ├── BaiTap3/
│   ├── BaiTap4/
│   └── BaiTap5/
├── Session 2/
└── Session 3/
```

---

## Tình huống 2: Sinh viên clone khóa học đã có

Bạn là sinh viên và muốn clone toàn bộ khóa học mà giảng viên đã tạo.

### Bước 1: Thiết lập và đăng nhập

```bash
ash auth login -t glpat-xxxxxxxxxxxxxxxxxxxx
```

### Bước 2: Fetch danh sách groups

```bash
# Lấy danh sách groups bạn có quyền truy cập
ash group fetch

# Xem danh sách
ash group list
```

**Output:**
```
ID        NAME                    PATH
12345     CNTT2 - Spring 2025     cntt2-spring-2025
```

### Bước 3: Clone toàn bộ khóa học

```bash
# Clone với HTTPS
ash group clone "CNTT2 - Spring 2025"

# Hoặc clone với SSH (nếu đã setup SSH key)
ash group clone "CNTT2 - Spring 2025" --git-proto ssh
```

**Kết quả:** Toàn bộ cấu trúc (group → subgroups → projects) được clone về local.

---

## Tình huống 3: Tạo và nộp bài tập hàng ngày

Quy trình làm bài và nộp bài hàng ngày.

### Bước 1: Vào thư mục Session

```bash
cd "CNTT2 - Spring 2025/Session 1"
```

### Bước 2: Làm bài tập

Mở project trong IDE và viết code:

```bash
code BaiTap1  # VS Code
# hoặc
nvim BaiTap1  # Neovim
```

### Bước 3: Nộp bài

```bash
# Nộp một project cụ thể
ash submit BaiTap1 -m "Hoàn thành bài tập 1"

# Nộp nhiều projects
ash submit BaiTap1 BaiTap2 -m "Hoàn thành bài 1 và 2"

# Nộp tất cả với message
ash submit --all -m "Update tất cả bài tập"

# Chế độ tương tác (chọn projects và nhập message)
ash submit
```

### Quy trình nhanh (Daily workflow)

```bash
# 1. Vào session hiện tại
cd "CNTT2 - Spring 2025/Session 1"

# 2. Pull cập nhật mới nhất
ash project sync

# 3. Làm bài...
# (viết code)

# 4. Nộp bài
ash submit --all -m "Cập nhật bài tập"
```

---

## Tình huống 4: Đồng bộ workspace

Khi bạn cần đồng bộ workspace với GitLab (ví dụ: làm việc trên máy khác).

### Đồng bộ Projects trong Subgroup

```bash
cd "CNTT2 - Spring 2025/Session 1"

# Sync tất cả projects
ash project sync
```

**Kết quả:**
- Projects mới trên GitLab → **Clone** về local
- Projects đã có → **Pull** cập nhật mới nhất

### Đồng bộ Subgroups trong Group

```bash
cd "CNTT2 - Spring 2025"

# Sync metadata subgroups
ash subgroup sync

# Sync và xóa thư mục của subgroups đã bị xóa
ash subgroup sync --clean
```

---

## 📊 Sơ đồ tổng quan

```
┌─────────────────────────────────────────────────────────────┐
│                         GitLab                              │
├─────────────────────────────────────────────────────────────┤
│  Group: CNTT2 - Spring 2025                                 │
│  ├── Subgroup: Session 1                                    │
│  │   ├── Project: BaiTap1                                   │
│  │   ├── Project: BaiTap2                                   │
│  │   └── ...                                                │
│  ├── Subgroup: Session 2                                    │
│  └── Subgroup: Session 3                                    │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ ash group clone / ash project sync
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                      Local Workspace                        │
├─────────────────────────────────────────────────────────────┤
│  CNTT2 - Spring 2025/                                       │
│  ├── .ash/group.json                                        │
│  ├── Session 1/                                             │
│  │   ├── .ash/subgroup.json                                 │
│  │   ├── BaiTap1/  ← git repo                               │
│  │   ├── BaiTap2/  ← git repo                               │
│  │   └── ...                                                │
│  ├── Session 2/                                             │
│  └── Session 3/                                             │
└─────────────────────────────────────────────────────────────┘
                            │
                            │ ash submit
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                    Push to GitLab                           │
└─────────────────────────────────────────────────────────────┘
```

---

## 💡 Mẹo và thủ thuật

### 1. Tạo alias cho các lệnh hay dùng

Thêm vào `~/.bashrc` hoặc `~/.zshrc`:

```bash
alias as="ash submit"
alias asa="ash submit --all -m"
alias aps="ash project sync"
```

Sử dụng:
```bash
asa "Update bài tập"  # = ash submit --all -m "Update bài tập"
```

### 2. Kiểm tra nhanh trước khi nộp

```bash
# Xem status của tất cả projects
for dir in */; do
  echo "=== $dir ===" 
  git -C "$dir" status -s
done
```

### 3. Pull tất cả trước khi làm việc

```bash
ash project sync  # Luôn chạy đầu tiên khi bắt đầu làm việc
```

### 4. Sử dụng SSH thay vì HTTPS

SSH nhanh hơn và không cần nhập token mỗi lần:

```bash
# Đăng nhập với SSH protocol
ash auth login -t <token> -g ssh

# Clone với SSH
ash group clone "My Group" --git-proto ssh
```

---

## ❓ Câu hỏi thường gặp

### Q: Lỗi "not in a subgroup folder"?

**A:** Bạn đang ở sai thư mục. Lệnh `ash project` và `ash submit` phải chạy từ thư mục subgroup (có file `.ash/subgroup.json`).

```bash
# Kiểm tra
ls .ash/subgroup.json

# Di chuyển đến đúng thư mục
cd "CNTT2 - Spring 2025/Session 1"
```

### Q: Lỗi "group not found in config"?

**A:** Group chưa được fetch. Chạy:

```bash
ash group fetch
ash group list
```

### Q: Làm sao để xóa group?

**A:**

```bash
ash group delete "Tên Group"
```

> ⚠️ Lệnh này xóa group trên GitLab. Thư mục local không bị xóa.

### Q: Push failed khi submit?

**A:** Có thể do conflict. Thử:

```bash
cd BaiTap1
git pull --rebase
git push
```

Hoặc nếu cần ghi đè:

```bash
git push --force  # ⚠️ Cẩn thận!
```
