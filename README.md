# BXSON Language Syntax Highlight

Extension VSCode này cung cấp tính năng tô sáng cú pháp (Syntax Highlighting) cơ bản cho **BXSON (Base-X Structured Object Notation)**, một định dạng dữ liệu cấu hình mở rộng từ JSON được tạo ra như một dự án custom của Teaserverse.

> **Tổng quan:** BXSON giữ lại toàn bộ cú pháp JSON và bổ sung khả năng nhúng dữ liệu binary cùng với comment.

---

## 🚀 Tính năng

Extension này hiện chỉ tập trung vào việc tô sáng chính xác các thành phần mở rộng của định dạng BXSON:

* **Hỗ trợ Base-X Nâng Cao:** Tô sáng các khối dữ liệu binary được mã hóa:
    * **Base32:** Cú pháp `b32{...}`.
    * **Base58:** Cú pháp `b58{...}`.
    * **Base64:** Cú pháp `b64{...}`.
* **Bình luận Dòng:** Hỗ trợ bình luận bắt đầu bằng `;;` (theo phong cách Teaser RUI).
* **Hỗ trợ JSON Cơ bản:** Tô sáng các thành phần tiêu chuẩn của JSON như chuỗi, số, `true`, `false`, và `null`.

## ⚙️ Cài đặt (Manual Installation)

Vì đây là một extension custom (và có thể không được publish lên VSCode Marketplace), bạn cần cài đặt thủ công:

1.  **Đóng gói:** Sử dụng công cụ `vsce` (Visual Studio Code Extension Manager) để đóng gói dự án của bạn:
    ```bash
    npm install -g vsce
    vsce package
    ```

2.  **Cài đặt:** Mở VS Code, đi tới tab Extensions (Ctrl+Shift+X). Chọn menu `...` (More Actions) và chọn **Install from VSIX....**

3.  Chọn file `.vsix` vừa được tạo.

## 📝 Cách sử dụng

Sau khi cài đặt, bất kỳ tệp nào có phần mở rộng là **`.bxson`** (hoặc mở file và chọn ngôn ngữ BXSON) sẽ tự động được áp dụng tính năng tô sáng cú pháp.

**Ví dụ:**
```bxson
;; File cấu hình chính của ứng dụng
{
    "meta": {
        "version": 0.1,
        "is_active": true
    },
    
    ;; Token API là dữ liệu binary, được mã hóa Base64
    "api_key": b64{
        Q09GRkVFX0FORF9TRUNSRVRT
    },

    ;; ID giao dịch, thường dùng Base58
    "tx_id": b58{
        3yN6c9pZq
    },

    "settings": {
        "timeout": 5000,
        "logging_level": "INFO"
    },
    
    ;; Mảng chứa các thuộc tính
    "features": [
        "metrics", 
        "telemetry"
    ]
}
```

## 💖 Tác giả

Được tạo ra bởi **Teaserverse**.

## Giấy phép

[MIT](LICENSE)