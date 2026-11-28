<div align="center">
  <img src="https://raw.githubusercontent.com/nyxvergil/Superstrike-x1/main/assest/bannerstrike.png" alt="Superstrike Free" width="760">

  <h3>Superstrike Playbook </h3>
  <p>Playbook tinh giản Windows 10/11 triển khai qua AME Wizard. Không Toolbox. Không tiến trình nền.</p>

  <p>
    <a href="https://github.com/nyxvergil/Superstrike-x1/releases"><img src="https://img.shields.io/badge/release-v1.0.0-5B21FF?style=flat-square" alt="Release"></a>
    <img src="https://img.shields.io/badge/OS-Windows%2010%20%2F%2011%20x64-0d0d10?style=flat-square" alt="OS">
    <img src="https://img.shields.io/badge/anti--cheat-compatible-0d0d10?style=flat-square" alt="Anti-Cheat">
    <a href="https://discord.gg/StrikeOS"><img src="https://img.shields.io/badge/discord-StrikeOS-5B21FF?style=flat-square&logo=discord&logoColor=white" alt="Discord"></a>
  </p>

  <p>
    <a href="https://github.com/nyxvergil/Superstrike-x1/releases">Tải xuống</a> ·
    <a href="#cài-đặt">Cài đặt</a> ·
    <a href="https://strikeos.site">Website</a> ·
    <a href="https://discord.gg/StrikeOS">Discord</a>
  </p>
</div>

---

## Tổng quan

**Superstrike** là Playbook mã nguồn mở chạy trực tiếp qua [AME Wizard](https://ameliorated.io/), loại bỏ bloatware, telemetry và tác vụ nền không cần thiết của Windows.

- **Không Toolbox:** Cấu hình được áp dụng trực tiếp một lần duy nhất qua AME Wizard. Không cài kèm phần mềm quản lý, script chạy nền hay ứng dụng bên thứ ba.
- **Không chỉnh sửa tệp hệ thống:** Không can thiệp `.dll` hay `.sys`. Tương thích đầy đủ với Riot Vanguard, Easy Anti-Cheat, BattlEye, FACEIT và Ricochet.
## Phạm vi thay đổi

| Hạng mục | Chi tiết kỹ thuật |
| :--- | :--- |
| **Lưu trữ** | Tắt Reserved Storage (~7 GB), chạy `StartComponentCleanup` (WinSxS), xóa bộ đệm `SoftwareDistribution\Download` và `CbsTemp` (~15–20 GB). |
| **Ứng dụng UWP** | Gỡ và khóa hơn 30 `PackageFamilyName` qua `Deprovisioned Store` (ngăn Windows Update tự cài lại Solitaire, News, Weather, Teams, Clipchamp). |
| **Service & Task** | Vô hiệu hóa hơn 45 Service và 35 Scheduled Task (`WinSAT`, `ScheduledDefrag`, `dps`, `DiagTrack`, CEIP, UScheduler `OutlookUpdate` / `DevHomeUpdate`). |
| **Độ trễ & Game** | Tắt Smart App Control telemetry (`VerifiedAndReputablePolicyState = 0`), kích hoạt sẵn `DirectPlay` và `LegacyComponents` (DirectX 9/11). |

## Cài đặt

### Yêu cầu
- **Windows 10:** 22H2 (Build `19045`) — x64
- **Windows 11:** 22H2 / 23H2 (Build `22621` / `22631`), 24H2 (Build `26100+`) — x64

### Thực hiện
1. Tải [AME Wizard Beta](https://download.ameliorated.io/AME%20Beta.zip) và tệp `Superstrike-Free.apbx` tại [Releases](https://github.com/nyxvergil/Superstrike-x1/releases).
2. Chạy `AME Wizard.exe` với quyền **Administrator**.
3. Kéo thả `Superstrike-Free.apbx` vào cửa sổ ứng dụng — mật khẩu: `malte`.
4. Chọn cấu hình bên dưới, nhấn **Next** và khởi động lại máy sau khi hoàn tất.

<details>
<summary>Tùy chọn cấu hình trong AME Wizard</summary>

<br>

| Tùy chọn | Mô tả | Mặc định |
| :--- | :--- | :---: |
| `Classic Windows 10 Context Menu` | Sử dụng menu chuột phải Windows 10 | Bật |
| `Keep Microsoft Edge Browser` | Giữ lại trình duyệt Microsoft Edge | Bật |
| `Keep Microsoft OneDrive Cloud Sync` | Giữ lại dịch vụ đồng bộ OneDrive | Tắt |

</details>

---

<div align="center">
  <sub>Superstrike Free · <a href="https://strikeos.site">StrikeOS</a></sub>
</div>
