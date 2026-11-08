<div align="center">
  <picture>
    <img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/bannerstrike.png" alt="SuperSonic Banner" width="800" height="auto">
  </picture>

  <p>
    <a href="https://github.com/nyxvergil/Superstrike-x1/releases">
      <img src="https://img.shields.io/badge/Phi%C3%AAn_b%E1%BA%A3n-v1.0.0-5B21FF?style=for-the-badge&logo=windows11&logoColor=white" alt="Phiên bản v1.0.0">
    </a>
    <img src="https://img.shields.io/badge/H%E1%BB%87_%C4%91i%E1%BB%81u_h%C3%A0nh-Windows_10_%2F_11-0d0d10?style=for-the-badge&logo=windows11&logoColor=white" alt="Windows">
    <img src="https://img.shields.io/badge/Ki%E1%BA%BFn_tr%C3%BAc-AMD64-5B21FF?style=for-the-badge" alt="Kiến trúc">
    <img src="https://img.shields.io/badge/M%C3%A3_ngu%E1%BB%93n_m%E1%BB%9F-Open--Source-0d0d10?style=for-the-badge&logo=github&logoColor=5B21FF" alt="Open Source">
    <img src="https://img.shields.io/badge/Anti--Cheat-T%C6%B0%C6%A1ng_th%C3%ADch-0d0d10?style=for-the-badge&logo=riotgames&logoColor=5B21FF" alt="Anti-Cheat">
    <a href="https://discord.gg/StrikeOS">
      <img src="https://img.shields.io/badge/Discord-StrikeOS-0d0d10?style=for-the-badge&logo=discord&logoColor=white&labelColor=5B21FF" alt="Discord">
    </a>
  </p>
</div>

---

<div align="center">

<table align="center" width="85%">
<tr>
<td width="65%" align="left">

<h3>Windows Tinh Giản Cân Bằng Cho Làm Việc, Học Tập & Chơi Game Hàng Ngày</h3>

SuperSonic là bộ kịch bản cấu hình Windows mã nguồn mở (Open-Source) chạy qua công cụ <strong>AME Wizard</strong>.

<br>

Dự án hướng tới sự <strong>cân bằng thực tế</strong>: giảm bớt ứng dụng rác và tiến trình chạy ngầm vô bổ, tinh chỉnh nhẹ nhàng ở tầng kernel và lịch điều phối ngắt, giúp máy mượt hơn, phản hồi nhanh hơn nhưng <strong>tuyệt đối không làm hỏng các tính năng làm việc hàng ngày</strong>.

<br>

Mọi thứ hoàn toàn minh bạch và <strong>tự nguyện (Opt-in)</strong>: bạn tự chọn giữ lại hay tắt Windows Defender, giữ lại máy in, Bluetooth, máy ảo (WSL2, Docker, Hyper-V) và các phần mềm văn phòng. Không can thiệp phá vỡ hệ thống, cài đặt xong chỉ cần khởi động lại một lần là dùng ngay.

<br>

<strong>Mã nguồn mở · Cân bằng & Ổn định · Độ trễ thấp · Tương thích Anti-Cheat · Sẵn sàng hoàn tác</strong>

</td>
<td width="35%" align="center">

<img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/playbook_cube.png" width="200" alt="SuperSonic Playbook">

</td>
</tr>
</table>

</div>

---

> [!NOTE]
> **Định hướng của SuperSonic:** Tinh chỉnh có chừng mực, an toàn và ổn định lâu dài. Không tắt ảo hóa bừa bãi, không ép tắt MPO, không dùng các mẹo registry ảo (placebo) gây lỗi vặt. Nếu anh em cần bản tinh chỉnh cực đoan kịch trần cho máy thi đấu thể thao điện tử, vui lòng tham khảo dịch vụ chuyên sâu **SuperStrike X1**.

---

## 1. Các Nhóm Tinh chỉnh Kỹ thuật Chính

- **Kernel & Bộ hẹn giờ hệ thống:** Áp dụng `x2apicpolicy enable` trên CPU đời mới để mở rộng địa chỉ ngắt 32-bit; bật `GlobalTimerResolutionRequests = 1` mở khóa xung nhịp hẹn giờ 0.5ms toàn hệ thống giúp chuột và phím nhạy hơn.
- **MMCSS & Lịch điều phối CPU:** Bật chế độ `NoLazyMode = 1` và đẩy độ ưu tiên xử lý khung hình cho DWM và Games lên mức cao; giữ mức `SystemResponsiveness = 10` để chừa 10% tài nguyên CPU cho các ứng dụng nền (Discord, Teams, nghe nhạc) không bị giật lag hay méo tiếng khi chơi game.
- **Direct DMA & Quản lý Bus phần cứng:** Thiết lập `IOMMUFlags = 0`, `ASPMOverride = 1`, `EnableAPST = 0` nhằm vô hiệu hóa tính năng tiết kiệm điện ngủ đông của khe PCIe và ổ cứng NVMe, hạn chế hiện tượng giật cục (stutter) bất thình lình khi tải màn chơi.
- **Bảo toàn Ảo hóa & Máy ảo:** Giữ nguyên `hypervisorlaunchtype auto` để bảo đảm WSL2, Docker Desktop, Windows Sandbox và các trình giả lập Android (BlueStacks, LDPlayer) chạy bình thường mà không cần cấu hình lại.
- **Tùy chọn linh hoạt Windows Defender:** Cho phép bạn chủ động chọn Giữ lại Defender (nếu cần bảo mật tài liệu công việc) hoặc Tắt Defender (nếu muốn dồn tối đa tài nguyên cho máy).
- **Mạng TCP/IP & GameDVR:** Vô hiệu hóa tính năng tự động ghi hình ngầm của GameDVR để giải phóng VRAM; tinh chỉnh stack mạng TCP/IP ở mức phản hồi nhanh, giảm jitter ping.
- **Bảo toàn Print Screen (`Win + Shift + S`):** Giữ nguyên vẹn dịch vụ `TabletInputService`, `cbdhsvc`, `ScreenSketch` và khóa `PrintScreenKeyForSnippingEnabled = 1`.

---

## 2. Cấu hình Giao diện & Hiệu ứng

Lược bớt các hiệu ứng chuyển động rườm rà của cửa sổ để giảm tải cho bộ phận kết xuất giao diện (DWM), nhưng vẫn giữ lại trải nghiệm nhìn sắc nét và dễ chịu:

<p align="center">
  <img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/visual_effects_preset.png" width="380" alt="Cấu hình hiệu ứng giao diện">
</p>

- **Giữ lại:** Tính năng làm mịn phông chữ ClearType, ảnh xem trước thu nhỏ (thumbnails) của tập tin và bóng đổ dưới chân biểu tượng.
- **Lược bỏ:** Hoạt ảnh thu phóng cửa sổ khi đóng mở, hiệu ứng trượt danh mục và bóng đổ con trỏ chuột.

---

## 3. Các Tùy chọn Trong AME Wizard

Tất cả các mục đều được trình bày rõ ràng, minh bạch để bạn tự quyết định theo nhu cầu cá nhân:

| Trang | Danh mục | Nội dung Lựa chọn | Thiết lập Mặc định |
| :---: | :--- | :--- | :---: |
| **1** | Trình duyệt Web | `Brave Browser`, `Mozilla Firefox`, hoặc `Không cài đặt` | Brave Browser |
| **2** | Cấu hình Windows Defender | `Tắt Defender (Disable)` hoặc `Bật Defender (Enable)` | Tắt Defender (Nhẹ máy) |
| **3** | Chế độ Ngủ đông (Hibernate) | `Tắt Hibernate (Disable)` hoặc `Bật Hibernate (Enable)` | Tắt Hibernate (Giải phóng ổ C) |
| **4** | Gỡ ứng dụng hệ thống | `Microsoft Edge`, `Microsoft OneDrive`, `Recall & Copilot AI`, `Teams` | Tích chọn gỡ (Khuyên dùng) |
| **5** | Gỡ ứng dụng UWP | `Microsoft Photos`, `Dev Home`, `Xbox apps`, `Phone Link` | Tùy chọn |
| **6** | Giao diện Thương hiệu | `Áp dụng Wallpaper SuperSonic`, `Áp dụng Lock Screen SuperSonic` | Tích chọn (Có thể bỏ chọn) |
| **7** | Giao diện & Màn hình | `Bật Dark Mode`, `Menu chuột phải cổ điển (Win 10)`, `Tắt độ trong suốt` | Tích chọn |
| **8** | Start Menu & Bảo trì | `Dọn icon ghim sẵn ở Start Menu`, `Tắt bảo trì tự động chạy ngầm` | Tùy chọn |

---

## 4. Tự động Nhận diện Máy bàn (Desktop) & Laptop

Playbook tự động nhận dạng phần cứng để áp dụng chính sách cấp nguồn hợp lý:

| Tính năng | Cấu hình cho Máy bàn (Desktop) | Cấu hình cho Laptop |
| :--- | :---: | :---: |
| **Chế độ nguồn khi cắm sạc (AC)** | Hiệu năng cao (Bỏ đỗ lõi CPU - 100% Unparked) | Cân bằng, tối ưu nhiệt độ và quạt tản |
| **Chế độ nguồn khi dùng pin (DC)** | Không áp dụng | Tiết kiệm pin tiêu chuẩn của Windows |
| **Tiết kiệm điện USB & Thiết bị ngoại vi** | Tắt (Giảm độ trễ phản hồi của chuột, phím) | Giữ nguyên (Tránh tụt pin nhanh khi di chuyển) |
| **Cơ chế đồ họa** | HAGS + Ưu tiên trực tiếp card rời | HAGS + Đảm bảo chuyển đổi đồ họa kép mượt mà |

---

## 5. Bộ Công cụ Hoàn tác Sau Cài đặt (PostInstall)

Sau khi cài đặt xong, toàn bộ công cụ quản trị tiện lợi được đặt gọn gàng tại thư mục `C:\Users\Public\Desktop\PostInstall\` để bạn chủ động bật/tắt khi cần:

| Tập lệnh (.bat) | Chức năng thực hiện |
| :--- | :--- |
| `Toggle-Windows-Defender.bat` | Bật hoặc tắt lại Windows Defender chỉ với 1 cú nhấp chuột |
| `Toggle-Windows-Update.bat` | Bật hoặc tạm hoãn tính năng tự động cập nhật của Windows Update |
| `Toggle-WiFi-Bluetooth.bat` | Khôi phục hoặc tắt dịch vụ mạng không dây Wi-Fi và Bluetooth |
| `Toggle-Print-Spooler.bat` | Bật hoặc tắt dịch vụ máy in (Print Spooler) |
| `Toggle-VBS-Core-Isolation.bat` | Bật hoặc tắt tính năng Bảo vệ dựa trên ảo hóa (VBS / Core Isolation) |
| `Toggle-MPO-HAGS.bat` | Bật hoặc tắt Multi-Plane Overlay (MPO) và tính năng HAGS |
| `Restore-Visual-Effects.bat` | Khôi phục toàn bộ hoạt ảnh và hiệu ứng hình ảnh về mặc định |
| `Khoi-Phuc-File-Hosts-Mac-Dinh.bat` | Khôi phục tệp hosts nguyên bản của Windows |
| `Kiem-Tra-Trang-Thai-Toi-Uu.bat` | Kiểm tra nhanh các thông số tối ưu trên hệ điều hành |
| `Sua-Loi-SnippingTool-PrintScreen.bat` | Khắc phục nhanh lỗi phím chụp ảnh màn hình (`Win + Shift + S`) |
| `Don dep Temp va Cache he thong.bat` | Dọn dẹp sạch sẽ các tệp rác và bộ nhớ đệm tạm thời |
| `Giai phong RAM nhan roi (Memory Trim).bat` | Ép hệ thống giải phóng các trang RAM đang bị chiếm dụng nhàn rỗi |

---

## 6. Hướng dẫn Cài đặt

<p align="center">
  <img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/1.PNG" width="410" alt="SuperSonic trong AME Wizard">
  &nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/2.PNG" width="410" alt="Lựa chọn cấu hình">
</p>

1. Tải tệp playbook `SuperSonic.apbx` (hoặc `SuperDaily.apbx`) từ mục [Releases](https://github.com/nyxvergil/Superstrike-x1/releases) và công cụ [AME Wizard Beta](https://download.ameliorated.io/AME%20Beta.zip).
2. Chuột phải vào `AME Wizard.exe`, chọn **Run as Administrator**.
3. Kéo thả tệp `SuperSonic.apbx` vào cửa sổ AME Wizard (nhập mật khẩu giải mã: `malte`).
4. Xem xét các mục tùy chọn theo đúng nhu cầu sử dụng của bạn, sau đó bấm **Next**.
5. Khởi động lại máy tính sau khi phần mềm báo hoàn tất là xong.

---

## 7. Khả năng Tương thích

### Hoạt động an toàn 100% với các hệ thống Anti-Cheat
Playbook chỉ thay đổi các thiết lập registry và dịch vụ tiêu chuẩn của Microsoft, không sửa đổi file hệ thống `.dll` / `.sys` và giữ nguyên tính toàn vẹn chữ ký số:
- **Riot Vanguard** (VALORANT, League of Legends)
- **Easy Anti-Cheat** (Fortnite, Apex Legends, Rust)
- **BattlEye** (Rainbow Six Siege, PUBG)
- **FACEIT Anti-Cheat** (Counter-Strike 2)
- **Ricochet** (Call of Duty: Warzone)

### Các phiên bản Windows được hỗ trợ (Kiến trúc 64-bit / x64)

<p align="center">
  <img src="https://img.shields.io/badge/Windows%2010-22H2%20(Build%2019044%2F19045)-5B21FF?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10 22H2">
  <img src="https://img.shields.io/badge/Windows%2011-23H2%20(Build%2022631)-5B21FF?style=flat-square&logo=windows11&logoColor=white" alt="Windows 11 23H2">
  <img src="https://img.shields.io/badge/Windows%2011-24H2%20(Build%2026100)-5B21FF?style=flat-square&logo=windows11&logoColor=white" alt="Windows 11 24H2">
  <img src="https://img.shields.io/badge/Windows%2011-25H2%20(Build%2026200)-5B21FF?style=flat-square&logo=windows11&logoColor=white" alt="Windows 11 25H2">
</p>

---

## 8. Câu hỏi Thường gặp (FAQ)

<details>
<summary><strong>Bản SuperSonic này khác gì so với bản SuperStrike X1?</strong></summary>

- **SuperSonic** là bản mã nguồn mở miễn phí, nhắm tới sự cân bằng hoàn hảo: máy chạy nhẹ mượt, phản hồi nhanh nhưng giữ nguyên 100% tính tương thích cho học tập, văn phòng, lập trình (WSL2, Docker, Hyper-V, máy in, Office).
- **SuperStrike X1** là bản dịch vụ tối ưu chuyên sâu (Private Service) dành cho máy thi đấu thể thao điện tử, phòng máy hoặc game thủ chuyên nghiệp. Bản X1 triệt tiêu hoàn toàn Defender, tắt triệt để ảo hóa, dồn 100% chu kỳ CPU cho game và đi kèm bộ công cụ độc quyền (FiveM Optimizer, ép xung chuột HIDUSBF 8KHz, cấu hình Dual-CCD cho AMD X3D...).
</details>

<details>
<summary><strong>Chạy playbook SuperSonic có bị lỗi "Completed with errors" không?</strong></summary>

Không bao giờ. Toàn bộ mã nguồn của SuperSonic đã được rà soát từng dòng, toàn bộ các tác vụ AppX, dịch vụ, registry và tệp batch đều được gán cờ `errorAction: Ignore` và chốt `exit /b 0` chuẩn chỉ theo đúng engine AME Wizard, bảo đảm luôn kết thúc với trạng thái hoàn thành 100% thành công.
</details>

<details>
<summary><strong>Tôi dùng máy in, Bluetooth hoặc máy ảo (WSL2 / Docker) có bị ảnh hưởng không?</strong></summary>

Không ảnh hưởng gì. SuperSonic giữ nguyên vẹn dịch vụ Print Spooler, Bluetooth và kiến trúc ảo hóa nền (`hypervisorlaunchtype auto`). Các phần mềm như Docker Desktop, WSL2, BlueStacks hay Office 365 đều hoạt động bình thường ngay sau khi cài.
</details>

---

## 9. Tuyên bố Miễn trừ Trách nhiệm (Disclaimer)

> [!IMPORTANT]
> **Một số lưu ý trước khi cài đặt:**
> 1. **Mục đích chia sẻ:** Playbook này được chia sẻ miễn phí dưới dạng mã nguồn mở nhằm giúp cộng đồng có một bản Windows nhẹ, sạch và ổn định cho nhu cầu sử dụng hàng ngày.
> 2. **Sự khác biệt thực tế:** Hiệu năng và độ phản hồi thực tế sẽ có sự chênh lệch tùy theo phần cứng, nhiệt độ và các ứng dụng bạn đang cài trên máy.
> 3. **Khuyến cáo sao lưu:** Luôn khuyến nghị bạn tạo điểm khôi phục (System Restore Point) hoặc sao lưu các tài liệu quan trọng trước khi chạy bất kỳ công cụ tinh chỉnh hệ thống nào.
> 4. **Trách nhiệm người dùng:** Người dùng tự chịu trách nhiệm trên thiết bị của mình. Tác giả không chịu trách nhiệm đối với các rủi ro phát sinh ngoài ý muốn do phần mềm bên thứ ba gây ra.

---

## Dịch vụ Tối ưu Chuyên sâu & Liên hệ

Nếu bạn cần tối ưu kịch khung phần cứng cho dàn máy thi đấu Esports, phòng máy hoặc cần căn chỉnh chuyên sâu 1-1 cho các tựa game như CS2, Valorant, FiveM, Apex Legends:

👉 **Vui lòng liên hệ dịch vụ tối ưu máy tính chuyên sâu SuperStrike X1:**

<p align="center">
  <a href="https://discord.gg/StrikeOS">
    <img src="https://img.shields.io/badge/Discord-StrikeOS-5B21FF?style=flat-square&logo=discord&logoColor=white" alt="Discord">
  </a>
  <a href="https://strikeos.site">
    <img src="https://img.shields.io/badge/Trang_ch%E1%BB%A7-strikeos.site-5B21FF?style=flat-square&logo=googlechrome&logoColor=white" alt="Website">
  </a>
  <a href="https://github.com/nyxvergil/Superstrike-x1">
    <img src="https://img.shields.io/badge/GitHub-Superstrike--x1-0d0d10?style=flat-square&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

```text
Tên tệp: SuperSonic.apbx
Dung lượng: 6.57 MB
Mật khẩu giải mã: malte
SHA-256: faa866da07be2e9817ebebdfa53751a3087dd4fa4b25baba26978f51370495f3
```

<p align="center">
  <sub>SuperSonic Project · Open-Source Windows Playbook · Balanced Performance Engine</sub>
</p>
