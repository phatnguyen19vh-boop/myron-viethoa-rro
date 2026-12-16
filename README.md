<div align="center">

# 🇻🇳 Myron HyperOS 4 — Layered RRO Vietnamese Localization

**Hệ thống Việt hóa tự động 2 tầng (Global `999` + China `900`) dành cho Redmi K90 Pro Max / POCO F8 Ultra (`myron`)**

[![Device](https://img.shields.io/badge/Device-Redmi%20K90%20Pro%20Max%20(myron)-FF6900?style=for-the-badge&logo=xiaomi&logoColor=white)](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro)
[![OS](https://img.shields.io/badge/OS-HyperOS%204%20%7C%20Android%2017-0078D7?style=for-the-badge&logo=android&logoColor=white)](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro/releases)
[![Root](https://img.shields.io/badge/APatch-No--Meta%20%26%20Stealth-2EA44F?style=for-the-badge)](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro)
[![Auto Build](https://img.shields.io/github/actions/workflow/status/phatnguyen19vh-boop/myron-viethoa-rro/build-rro.yml?style=for-the-badge&label=RRO%20Pipeline)](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro/actions)

*Thuần Runtime Resource Overlay (RRO) • Không cần LSPosed • Không cần Metamodule • Tự ẩn dấu vết mount trước ứng dụng Ngân hàng & VNeID*

</div>

---

## ✨ Tính năng nổi bật

- **🎯 Kiến trúc RRO phân tầng thông minh (`Priority 999` + `Priority 900`):**
  - **Lớp 1 — Global Official (`priority=999`):** Trích xuất trực tiếp gói ngôn ngữ `values-vi` chuẩn gốc từ ROM Quốc tế (`POCO F8 Ultra`), đảm bảo thuật ngữ hệ thống chuẩn xác và đồng bộ.
  - **Lớp 2 — China Exclusive (`priority=900`):** Tự động lọc các tính năng độc quyền chỉ có trên ROM nội địa Trung Quốc (`Redmi K90 Pro Max`) và dịch chuẩn văn phong HyperOS bằng **Gemini AI** kết hợp bộ từ điển thuật ngữ UI chuyên biệt.
- **🛡️ Hoạt động độc lập — Không cần Metamodule:**
  - Tích hợp sẵn kịch bản `post-fs-data.sh` tự tạo vùng đệm `tmpfs` sạch trên RAM cho `/product/overlay` và gắn nhãn SELinux `u:object_r:system_file:s0`.
  - Loại bỏ hoàn toàn sự phụ thuộc vào `meta-overlayfs` hay `meta-magic_mount`, tránh phát sinh đường dẫn `lowerdir=/data/adb/modules` trong bảng phân vùng.
- **🕵️ Tàng hình trước ứng dụng Tài chính & VNeID:**
  - Kịch bản `service.sh` chạy ngầm sử dụng `busybox nsenter` để tự động gỡ bỏ (`umount -l`) điểm mount `/product/overlay` **riêng bên trong không gian mount (mount namespace)** của các ứng dụng Ngân hàng, Ví điện tử và VNeID.
  - Tiến trình cốt lõi `system_server` vẫn duy trì bộ đệm tiếng Việt toàn hệ thống trong khi `/proc/<pid>/mountinfo` của ứng dụng nhạy cảm hoàn toàn sạch dấu vết.
- **🧹 Tinh gọn & Sạch ứng dụng rác nội địa:**
  - Tự động loại bỏ 15 gói bloatware nội địa Trung Quốc (`com.android.browser`, `com.miui.video`, `com.xiaomi.gamecenter`, `com.xiaomi.market`...) để tối ưu dung lượng module và thời gian khởi động.
- **⚙️ Quy trình tự động hóa khép kín qua GitHub Actions:**
  - Tự động theo dõi bản phát hành OTA mới nhất, bung `payload.bin`, biên dịch tài nguyên qua `aapt2` và xuất bản 2 gói module hoàn chỉnh lên mục **Releases**.

---

## 🏗️ Kiến trúc hoạt động

```text
┌─────────────────────────┐       ┌─────────────────────────┐
│    ROM Global (myron)   │       │    ROM China (myron)    │
│  (Trích xuất values-vi) │       │ (Lọc chuỗi CN độc quyền)│
└────────────┬────────────┘       └────────────┬────────────┘
             │                                 │
             ▼                                 ▼
      [ overlays/ ]             [ Gemini AI + Từ điển HyperOS ]
             │                                 │
             │                                 ▼
             │                        [ overlays-cn/ ]
             └────────────────┬────────────────┘
                              ▼
              ┌───────────────────────────────┐
              │   aapt2 Compile & Sign APK    │
              │  Global (999)  +  China (900) │
              └───────────────┬───────────────┘
                              │
         ┌────────────────────┴────────────────────┐
         ▼                                         ▼
┌─────────────────────────────────┐ ┌─────────────────────────────────┐
│ Myron-VietHoa-Framework-SystemUI│ │      Myron-VietHoa-Apps         │
│  (android + com.android.systemui)│ │   (Settings & ~40 System Apps)  │
└────────────────┬────────────────┘ └────────────────┬────────────────┘
                 └─────────────────┬─────────────────┘
                                   ▼
     [ post-fs-data.sh: Nạp tmpfs /product/overlay (No-Meta) ]
                                   │
                                   ▼
     [ service.sh: nsenter umount khỏi Ngân hàng & VNeID ]
```

---

## 📦 Danh sách Module xuất xưởng

Mỗi bản phát hành trong mục **[Releases](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro/releases)** gồm 2 tệp ZIP tách biệt để dễ quản lý và cập nhật độc lập:

| Tên tệp Module | ID Module | Phạm vi bao phủ |
| :--- | :--- | :--- |
| **`Myron-VietHoa-Framework-SystemUI-*.zip`** | `myron_viethoa_framework_sysui` | Nhân hệ thống Android (`android`) và Giao diện hệ thống (`com.android.systemui` — Trung tâm điều khiển, Thanh trạng thái, Màn hình khóa). |
| **`Myron-VietHoa-Apps-*.zip`** | `myron_viethoa_apps` | Ứng dụng Cài đặt (`com.android.settings`), Bảo mật, Màn hình chính, Máy ảnh, Điện thoại và hơn 40 gói dịch vụ lõi của HyperOS. |

---

## 🚀 Hướng dẫn cài đặt (APatch)

1. Truy cập trang **[Releases](https://github.com/phatnguyen19vh-boop/myron-viethoa-rro/releases)** và tải cả 2 tệp ZIP mới nhất về điện thoại.
2. Mở ứng dụng **APatch** → chuyển sang tab **Modules** → chọn **Install** và flash lần lượt cả 2 tệp ZIP *(không cần cài thêm Metamodule hay LSPosed)*.
3. Khởi động lại thiết bị (**Reboot**).
4. **Cấu hình ẩn dấu vết cho app nhạy cảm:**
   - Vào tab **SuperUser** trong **APatch** → chọn từng ứng dụng **Ngân hàng**, **VNeID** và ví điện tử → gạt bật tùy chọn **Exclude modifications** (Loại trừ sửa đổi).

---

## 🔍 Kiểm tra trạng thái hoạt động qua Termux

Mở **Termux** trên điện thoại và chạy đoạn lệnh sau để kiểm tra số lượng gói RRO đã nạp, trạng thái kích hoạt và độ sạch của `mountinfo` bên trong VNeID:

```bash
su -c '
echo "=== 1. SO GOI RRO TRONG /product/overlay ==="
ls -1 /product/overlay/VietHoa_*.apk 2>/dev/null | wc -l

echo "=== 2. TRANG THAI KICH HOAT (999 & 900) ==="
cmd overlay list | grep "vi.rro.myron" | head -n 10

echo "=== 3. TIEN TRINH AN MOUNT ==="
pgrep -af "myron_viethoa_.*/service.sh"

echo "=== 4. KIEM TRA MOUNTINFO CUA VNID ==="
PID=$(pidof com.vnid)
[ -n "$PID" ] && (grep "/product/overlay" /proc/$PID/mountinfo || echo "OK - Khong thay /product/overlay trong VNeID") || echo "Chua mo VNeID"
'
```

---

## ⚠️ Lưu ý & Ghi công

- Bộ module can thiệp hoàn toàn ở mức **Systemless RRO trên RAM (`tmpfs`)**, không sửa đổi phân vùng vật lý `system` hay `product`. Nếu gặp xung đột sau khi nâng cấp OTA, chỉ cần tắt module trong APatch hoặc khởi động vào Safe Mode để vô hiệu hóa.
- Dự án sử dụng dữ liệu cập nhật từ [XiaomiFirmwareUpdater](https://github.com/XiaomiFirmwareUpdater), công cụ giải nén [payload-dumper-go](https://github.com/ssut/payload-dumper-go) và [Apktool](https://github.com/iBotPeaches/Apktool).
