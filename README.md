# Delta Force Garena - Auto Redeem Script 🎁

Một đoạn mã JavaScript nhỏ gọn giúp tự động hóa quá trình nhập hàng loạt Giftcode trên trang đổi thưởng chính thức của Delta Force (Garena). 

Thay vì phải copy-paste và click mỏi tay cho từng mã, script này sẽ giúp bạn xử lý toàn bộ danh sách chỉ với 1 thao tác.

## 🚀 Tính năng nổi bật

- **Tự động nhận diện danh sách:** Nhận input là một đoạn text chứa các code phân tách bằng dấu xuống dòng (rất tiện để copy/paste).
- **Auto-Submit:** Tự động điền code và click nút "Đổi".
- **Auto-Close Popup:** Tự động phát hiện và đóng các hộp thoại thông báo ("Thành công", "Code sai", "Code hết hạn", ...) để luồng chạy không bị gián đoạn.
- **Cơ chế Delay an toàn:** Tích hợp thời gian chờ (4.5 giây) giữa các lần nhập để tránh bị hệ thống block do spam (Rate Limit).
- **Kiểm tra đăng nhập:** Tự động dừng và cảnh báo nếu người dùng chưa đăng nhập tài khoản.

## 📋 Hướng dẫn sử dụng

Script chạy trực tiếp trên Console của trình duyệt (phía Client). Không cần cài đặt bất kỳ phần mềm hay extension nào.

**Bước 1:** Truy cập trang đổi quà chính thức: [Trung Tâm Đổi Quà Delta Force](https://redeem.df.garena.sg/vi/cdkgarena.html) và **Đăng nhập** tài khoản của bạn.
**Bước 2:** Bấm phím `F12` (hoặc `Ctrl + Shift + I` / `Cmd + Option + I` trên Mac) để mở Developer Tools, sau đó chọn tab **Console**.
**Bước 3:** Copy toàn bộ đoạn code bên dưới. Bạn có thể thay thế danh sách code của bạn vào phần `rawCodes` nếu muốn.
**Bước 4:** Dán vào Console, nhấn **Enter** và để script tự động làm việc! ☕

---

## 🛠️ Fix lỗi không dán được code (Pasting Error)

Các trình duyệt hiện đại (Chrome, Edge...) có cơ chế bảo mật chặn dán mã lạ vào Console để chống hack (Self-XSS). Nếu bạn nhấn `Ctrl + V` mà không dán được và thấy thông báo cảnh báo (thường là chữ màu đỏ hoặc vàng), hãy làm như sau:

1. Gõ tay dòng chữ này vào Console: `allow pasting`
2. Nhấn **Enter**.
3. Bây giờ bạn đã có thể dán (`Ctrl + V`) đoạn code bên dưới vào bình thường.

---

## 💻 Code

Copy toàn bộ đoạn code dưới đây:

```javascript
/**
 * Delta Force Garena - Auto Redeem Script
 * Dán thẳng vào Console (F12) để chạy.
 */

// Thay thế danh sách code của bạn vào đây (mỗi code 1 dòng)
const rawCodes = `
DFUTS26GR1303C65
DFUTS26GR1303C39
DFUTS26GR1303C98
DFUTS26GR1203C46
DFUTS26GR1203C83
DFUTS26GR1203C72
DFUTS26GR1403C24
DFUTS26GR1403C52
DFUTS26GR1403C87
DFUTS26GR1503C33
DFUTS26GR1503C74
DFUTS26GR1503C91
DFAXIOM33
DFmomentum423
DFmoment479
10KSUBSYOUTUBEDERTNK
`;

// Tách dòng và làm sạch dữ liệu
const codes = rawCodes.trim().split('\n').map(c => c.trim()).filter(c => c !== "");

async function redeemDeltaForceCodes() {
    const unloginState = document.getElementById('unlogin');
    if (unloginState && unloginState.style.display !== 'none') {
        console.error("%c LỖI: Bạn chưa đăng nhập! Vui lòng đăng nhập trước khi chạy script.", "color: red; font-size: 14px; font-weight: bold;");
        return;
    }

    console.log(`%c Bắt đầu tiến trình... Tìm thấy tổng cộng ${codes.length} mã code!`, "color: yellow; font-size: 14px; font-weight: bold;");
    
    for (let i = 0; i < codes.length; i++) {
        const code = codes[i];
        console.log(`%c [${i + 1}/${codes.length}] Đang xử lý code: ${code}`, "color: cyan; font-weight: bold;");

        const inputField = document.querySelector('.exc-input');
        const submitBtn = document.querySelector('.btn-exchange');

        if (inputField && submitBtn) {
            inputField.value = code;
            inputField.dispatchEvent(new Event('input', { bubbles: true }));
            inputField.dispatchEvent(new Event('change', { bubbles: true }));

            submitBtn.click();

            // Chờ 4.5 giây để server xử lý
            await new Promise(resolve => setTimeout(resolve, 4500)); 

            // Tự động đóng popup thông báo
            const closeBtn = document.querySelector('.dia-tips .btn-close');
            if (closeBtn && closeBtn.offsetParent !== null) { 
                closeBtn.click();
                await new Promise(resolve => setTimeout(resolve, 500)); 
            }
        } else {
            console.error("Không tìm thấy ô nhập hoặc nút đổi quà. Cấu trúc web có thể đã thay đổi.");
            break;
        }
    }
    console.log("%c 🎉 Đã chạy xong toàn bộ danh sách!", "color: #00ff00; font-size: 16px; font-weight: bold;");
}

redeemDeltaForceCodes();
