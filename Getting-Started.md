# 🚀 Bắt đầu nhanh

Hướng dẫn này sẽ giúp bạn cài đặt và thiết lập ASH trong vài phút.

---

## 📥 Cài đặt

### Windows (qua Winget)

```bash
winget install warmdev.ash
```

### macOS (qua Homebrew) — *sắp ra mắt*

```bash
brew install warmdev/tap/ash
```

### Linux / Build từ source

Đảm bảo bạn đã cài **Go 1.22+**, sau đó:

```bash
git clone https://github.com/warmdev/ash.git
cd ash
go build -o ash .
sudo mv ash /usr/local/bin/
```

### Xác minh cài đặt

```bash
ash -v
# Output: ash v2.0.1
```

---

## 🔐 Thiết lập xác thực

### Bước 1: Tạo Personal Access Token

1. Đăng nhập vào GitLab (ví dụ: `git.rikkei.edu.vn`)
2. Vào **Settings** → **Access Tokens**
3. Tạo token mới với các quyền:
   - `api` - Full API access
   - `read_repository` - Đọc repository
   - `write_repository` - Ghi repository
4. Sao chép token (chỉ hiển thị 1 lần!)

### Bước 2: Đăng nhập với ASH

```bash
# Sử dụng HTTPS (mặc định)
ash auth login -t <your-token>

# Sử dụng SSH
ash auth login -t <your-token> -g ssh
```

**Các tùy chọn:**

| Flag | Mặc định | Mô tả |
|------|----------|-------|
| `-t, --token` | *(bắt buộc)* | Personal Access Token |
| `--hostname` | `git.rikkei.edu.vn` | Hostname của GitLab |
| `--api-host` | `git.rikkei.edu.vn:443` | API host (host:port) |
| `--api-protocol` | `https` | API protocol (http/https) |
| `-g, --git-protocol` | `https` | Git protocol (ssh/https) |

### Bước 3: Kiểm tra trạng thái

```bash
ash doctor
```

**Kết quả mong đợi:**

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

## 🎯 Lệnh đầu tiên

Sau khi thiết lập xong, hãy thử fetch danh sách group:

```bash
# Lấy danh sách group bạn sở hữu
ash group fetch

# Xem danh sách group đã lưu
ash group list
```

---

## ▶️ Tiếp theo

- [[Command Reference]] - Tìm hiểu chi tiết về từng lệnh
- [[Workflow]] - Hướng dẫn sử dụng thực tế
