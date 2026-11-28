# vGlow 4K Live Studio

Bộ làm đẹp livestream 4K thời gian thực cho Windows: làm mịn da, chỉnh tông màu, bắt sáng, kéo dài chân, phát hình qua NDI® sang vMix / OBS.

**[⬇ Tải bản mới nhất](../../releases/latest)** · [English below](#english)

## Yêu cầu
- Windows 10 / 11 64-bit
- Card NVIDIA **RTX 3060 trở lên** (RTX 30 / 40 / 50) + **driver NVIDIA bản 570 trở lên**. Máy không có card NVIDIA vẫn chạy nhưng chậm ở 4K.
- [NDI Runtime](https://ndi.link/NDIRedistV6) (miễn phí) để phát hình sang phần mềm livestream. vGlow sẽ nhắc nếu máy chưa cài.

## Cài đặt
1. Tải `vGlow_Setup_x.y.z.exe` ở mục [Releases](../../releases/latest) và chạy.
2. Bộ cài chưa ký số nên Windows có thể cảnh báo: bấm **More info → Run anyway**.
3. Đọc và chọn **Tôi đồng ý** với điều khoản sử dụng để cài tiếp.

## Dùng nhanh
1. Mục **Nguồn & phát**: chọn capture card / camera và độ phân giải, bấm **Mở camera**.
2. Mục **Làm đẹp**: chọn kiểu có sẵn hoặc chỉnh các thanh trượt.
3. Bấm **Phát trực tiếp**, rồi trong vMix / OBS thêm nguồn **NDI** tên `TÊN-MÁY (vGlow_1)`.
4. Đổi ngôn ngữ / giao diện sáng: menu **⋮ → Ngôn ngữ và giao diện**.

Gặp lỗi: menu **⋮ → Mở thư mục log** (`%APPDATA%\vGlow\logs`).

## Điều khoản
vGlow miễn phí, chỉ phát hành bộ cài (không công khai mã nguồn). Khi cài, bạn đồng ý với [điều khoản sử dụng](TERMS.md#tiếng-việt). Danh sách thành phần bên thứ ba và giấy phép nằm trong thư mục cài đặt (`THIRD_PARTY_NOTICES.txt`, thư mục `licenses`).

---

## English

Real-time 4K livestream beauty filter for Windows: skin smoothing, tone, highlight, leg lengthening, output over NDI® to vMix / OBS.

**[⬇ Download the latest version](../../releases/latest)**

### Requirements
- Windows 10 / 11 64-bit
- NVIDIA **RTX 3060 or newer** (RTX 30 / 40 / 50) with **NVIDIA driver 570 or newer**. Without an NVIDIA GPU it still runs, but slowly at 4K.
- [NDI Runtime](https://ndi.link/NDIRedistV6) (free) to send video to your streaming software. vGlow reminds you if it is missing.

### Install
1. Download `vGlow_Setup_x.y.z.exe` from [Releases](../../releases/latest) and run it.
2. The installer is not code-signed yet, so Windows may warn you: click **More info → Run anyway**.
3. Read and accept the terms of use to continue.

### Quick start
1. **Source & output**: choose your capture card / camera and resolution, click **Open camera**.
2. **Beauty**: pick a preset or adjust the sliders.
3. Click **Go live**, then add an **NDI** source named `PC-NAME (vGlow_1)` in vMix / OBS.
4. Language / light theme: menu **⋮ → Language and theme**.

Problems: menu **⋮ → Open log folder** (`%APPDATA%\vGlow\logs`).

### Terms
vGlow is free; only the installer is published (the source code is not public). By installing you accept the [terms of use](TERMS.md#english). Third-party components and their licenses are listed in the installation folder (`THIRD_PARTY_NOTICES_EN.txt`, `licenses` folder).

---

NDI® is a registered trademark of Vizrt NDI AB. "Python" and the Python logos are trademarks or registered trademarks of the Python Software Foundation. vGlow is not affiliated with or endorsed by these organizations.

Tác giả / Author: trunghieu-bui
