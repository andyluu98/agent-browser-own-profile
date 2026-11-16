# 08. Dùng với Google Antigravity

Bộ công cụ viết cho Claude Code nhưng chạy được trong Antigravity: phần điều khiển Chrome là chương trình độc lập (`run.bat`, `run.sh`), skill chỉ là file hướng dẫn. Antigravity đọc skill trong `.agents/skills/` của dự án, Agent gọi `run.bat` qua Terminal.

## 1. Chuẩn bị máy (một lần)

| Cần | Ghi chú |
|---|---|
| Google Chrome | Bản thường, không cần bật remote debugging |
| Python 3.11 trở lên | Windows: tích ô "Add python.exe to PATH" khi cài. Không cần cài thêm thư viện |
| Antigravity | Đã mở một thư mục dự án |

## 2. Đặt bộ công cụ vào dự án

1. Mở https://github.com/andyluu98/agent-browser-own-profile, bấm **Code**, chọn **Download ZIP**.
2. Giải nén vào thư mục `cong-cu` trong dự án. Thư mục giải nén ra tên `agent-browser-own-profile-main`: đổi tên thành `agent-browser-own-profile`.
3. Kiểm tra có hai file `cong-cu/agent-browser-own-profile/run.bat` và `cong-cu/agent-browser-own-profile/skills/agent-browser-own-profile/SKILL.md`.

```
du-an/
├── .agents/
│   └── skills/
│       └── agent-browser-own-profile/   chép từ cong-cu/.../skills/
└── cong-cu/
    └── agent-browser-own-profile/       bộ công cụ: run.bat, abkit/, docs/
```

## 3. Cài skill và chạy setup

Dán vào Antigravity:

```
Tôi gửi bạn: thư mục cong-cu/agent-browser-own-profile, là bộ công cụ điều khiển Chrome đã đăng nhập của tôi.

Việc cần làm:
1. Đọc cong-cu/agent-browser-own-profile/README.md và docs/08_dung-voi-antigravity.md.
2. Chép thư mục cong-cu/agent-browser-own-profile/skills/agent-browser-own-profile vào .agents/skills. Trùng tên thì hỏi tôi, không ghi đè.
3. Chạy cong-cu\agent-browser-own-profile\run.bat setup (macOS: run.sh setup). Nói tôi biết lệnh làm gì, chờ tôi cho phép rồi mới chạy.

Kết quả: báo dòng cuối của lệnh setup. Phải có chữ SẴN SÀNG.
```

Lần đầu, `setup` tải agent-browser bản 0.42.0 từ trang phát hành chính thức (khoảng 19 MB trên Windows) và đối chiếu mã SHA-256.

## 4. Đăng nhập một lần cho từng trang

Công cụ dùng một Chrome riêng, tách khỏi Chrome bạn dùng hằng ngày. Lần đầu làm việc với trang nào, Agent chạy `login --site <trang> --no-wait`, Chrome riêng mở ra, bạn tự đăng nhập, **đóng hẳn cửa sổ đó** rồi báo Agent. Các lần sau không phải đăng nhập lại.

| Trang | Tên trong lệnh |
|---|---|
| TikTok Studio (đăng video) | `tiktok-studio` |
| Facebook | `facebook` |
| Instagram | `instagram` |
| Shopee | `shopee` |

Không gõ mật khẩu vào khung chat. Gặp captcha thì tự làm trên cửa sổ Chrome hoặc bỏ qua; công cụ không giải hộ.

## 5. Đăng bài có duyệt

Lệnh đăng bài (`tiktok-post`, `facebook-post`, `instagram-post`) chạy lần đầu **không bao giờ bấm Đăng**: đi tới nút Đăng rồi in "CẦN XÁC NHẬN". Agent hỏi bạn trong khung chat, nêu rõ trang, file, caption. Bạn đồng ý rõ ràng thì Agent chạy lại đúng lệnh đó, thêm `--yes`. Mỗi bài một lần đồng ý.

## 6. Dữ liệu nằm ở đâu

Hồ sơ Chrome (giữ phiên đăng nhập), kết quả, nhật ký nằm ngoài dự án:

- Windows: `%LOCALAPPDATA%\agent-browser-own-profile\`
- macOS: `~/Library/Application Support/agent-browser-own-profile/`

Nhờ vậy khi nén, chia sẻ thư mục dự án, phiên đăng nhập không đi theo. Không chép thư mục này vào dự án.

## 7. Lỗi hay gặp

| Báo | Cách xử lý |
|---|---|
| CHƯA CÓ PYTHON 3.11+ | Cài Python 3.11 trở lên, tích "Add python.exe to PATH", mở lại Antigravity |
| Trang yêu cầu đăng nhập | Agent chạy `ab close` rồi `login --site <trang> --no-wait`, bạn đăng nhập và đóng cửa sổ |
| Agent không tìm thấy công cụ | Kiểm tra lại tên thư mục `cong-cu/agent-browser-own-profile` (bỏ đuôi `-main`) |
| Lệnh `login` báo hồ sơ đang dùng | Agent chạy `ab close` rồi chạy lại `login` |

Thêm chi tiết: [docs/05](05_xu-ly-loi.md).
