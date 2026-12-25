# git-git-git

# Git và GitHub – Khởi tạo và nộp repository

## 1. Mục tiêu

Tài liệu này trình bày các câu lệnh Git cơ bản được sử dụng để khởi tạo repository trên máy tính, liên kết repository local với GitHub và đẩy mã nguồn lên GitHub.

Repository dùng để nộp bài cần:
- Được đặt ở chế độ **Public** để người chấm có thể truy cập.
- Có ít nhất file `README.md`.
- Đã push nội dung lên nhánh chính (thường là `main`).
- Có đường dẫn repository chính xác và liên quan đến bài tập.

## 2. Ý nghĩa các câu lệnh Git

### `git init`

Khởi tạo một Git repository mới trong thư mục hiện tại.

Sau khi chạy lệnh, Git tạo thư mục ẩn `.git` để lưu lịch sử commit, cấu hình và thông tin quản lý phiên bản của dự án.

```bash
git init
```

### `git remote add origin`

Thêm một remote có tên `origin`, trỏ đến repository trên GitHub.

Remote giúp repository local biết địa chỉ repository từ xa để có thể push hoặc pull dữ liệu.

```bash
git remote add origin https://github.com/<username>/<repository>.git
```

Trong đó:
- `remote add`: thêm một địa chỉ repository từ xa.
- `origin`: tên quy ước thường dùng cho remote chính.
- URL: địa chỉ repository trên GitHub.

### `git add`

Đưa các file đã thay đổi vào Staging Area, chuẩn bị cho commit tiếp theo.

```bash
git add README.md
```

Có thể thêm tất cả file và thay đổi trong thư mục hiện tại bằng:

```bash
git add .
```

### `git commit -m`

Tạo một commit để lưu lại trạng thái các file đang nằm trong Staging Area.

Tham số `-m` cho phép viết thông điệp mô tả nội dung commit.

```bash
git commit -m "Add README and project files"
```

Commit lưu lại một mốc trong lịch sử phiên bản ở repository local. Lệnh này chưa tự động tải nội dung lên GitHub.

### `git push`

Đẩy các commit từ repository local lên repository từ xa.

```bash
git push -u origin main
```

Trong đó:
- `push`: tải các commit local lên remote.
- `origin`: remote đích.
- `main`: nhánh cần đẩy lên.
- `-u`: thiết lập upstream để những lần push/pull sau có thể dùng lệnh ngắn hơn.

## 3. Quy trình thực hiện mẫu

Thực hiện trong thư mục dự án:

```bash
git init
git remote add origin https://github.com/<username>/<repository>.git
git add .
git commit -m "Initial commit"
git branch -M main
git push -u origin main
```

Thay `<username>` và `<repository>` bằng tên tài khoản GitHub và tên repository thực tế.

Nếu remote `origin` đã được cấu hình trước đó, không chạy lại `git remote add origin`. Có thể kiểm tra URL remote bằng:

```bash
git remote -v
```

## 4. Kiểm tra trước khi nộp bài

- [ ] Repository GitHub được đặt ở chế độ Public.
- [ ] Repository có file `README.md`.
- [ ] Các file cần nộp đã được commit.
- [ ] Đã push commit lên nhánh `main`.
- [ ] Mở được repository bằng cửa sổ trình duyệt riêng tư hoặc khi chưa đăng nhập GitHub.
- [ ] Link nộp bài trỏ đúng repository chứa sản phẩm của bài tập.
- [ ] README mô tả đúng nội dung repository, không phải mô tả của một dự án khác.

## 5. Thông tin repository nộp bài

- **Repository URL:** [Dán link repository GitHub tại đây]
- **Branch:** `main`
- **File README:** `README.md`

> Lưu ý: Tên repository và nội dung README cần khớp với bài tập đang nộp. Không sử dụng link của một dự án khác, ví dụ `schoolOS`, nếu bài tập yêu cầu nộp repository `my-new-project`.
