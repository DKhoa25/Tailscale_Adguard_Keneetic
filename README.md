# 🚀 Keenetic Tailscale + AdGuard Home Installer

[![Version](https://img.shields.io/badge/version-5.0-blue.svg)](https://github.com/DKhoa25/keenetic-tailscale-adguard)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![OpenWrt](https://img.shields.io/badge/OpenWrt-22.03+-orange.svg)](https://openwrt.org/)
[![Keenetic](https://img.shields.io/badge/Keenetic-Compatible-brightgreen.svg)](https://keenetic.com/)

**Một script cài đặt tự động hoàn chỉnh cho Tailscale và AdGuard Home trên router Keenetic/OpenWrt.**

---

## 📋 Mục Lục

- [Tính Năng Nổi Bật](#-tính-năng-nổi-bật)
- [Yêu Cầu Hệ Thống](#-yêu-cầu-hệ-thống)
- [Cài Đặt Nhanh](#-cài-đặt-nhanh)
- [Hướng Dẫn Chi Tiết](#-hướng-dẫn-chi-tiết)
- [Cấu Hình Sau Cài Đặt](#-cấu-hình-sau-cài-đặt)
- [Xử Lý Sự Cố](#-xử-lý-sự-cố)
- [Gỡ Cài Đặt](#-gỡ-cài-đặt)
- [Ủng Hộ Tác Giả](#-ủng-hộ-tác-giả-donate)
- [Đóng Góp](#-đóng-góp)
- [Giấy Phép](#-giấy-phép)

---

## ✨ Tính Năng Nổi Bật

### 🛡️ Tailscale
- **Mesh VPN** - Kết nối an toàn giữa các thiết bị
- **NAT Traversal** - Vượt tường lửa và NAT tự động
- **Zero Config** - Không cần cấu hình phức tạp
- **Magic DNS** - Truy cập thiết bị bằng tên thay vì IP
- **Tự động khởi động** - Service chạy cùng hệ thống

### 🛡️ AdGuard Home
- **Chặn quảng cáo** - Toàn bộ mạng nội bộ
- **Bảo vệ quyền riêng tư** - Không theo dõi người dùng
- **DNS over HTTPS/TLS** - Mã hóa truy vấn DNS
- **Giao diện quản lý** - Dashboard trực quan, dễ sử dụng
- **Bộ lọc tùy chỉnh** - Thêm filter theo nhu cầu

### ⚙️ Script Thông Minh
- ✅ **Tự động kiểm tra** - Môi trường, dung lượng, kết nối
- ✅ **Backup tự động** - Sao lưu cấu hình cũ trước khi cài mới
- ✅ **Xử lý lỗi thông minh** - Bắt lỗi và khôi phục khi cần
- ✅ **Log chi tiết** - Ghi nhật ký để dễ dàng debug
- ✅ **Hỗ trợ đa kiến trúc** - ARM, MIPS, x86, và nhiều hơn nữa

---

## 🔧 Yêu Cầu Hệ Thống

### Router / Hệ Thống
| Yêu cầu | Chi tiết |
|---------|----------|
| **Hệ điều hành** | OpenWrt 22.03+ hoặc Keenetic OS |
| **Kiến trúc** | aarch64, arm64, armv7l, mips, mips64, i386, x86_64 |
| **Dung lượng trống** | Tối thiểu 50MB trên partition `/opt` |
| **Kết nối mạng** | Cần truy cập Internet để tải gói và source |
| **Quyền** | Root/admin access |

### Phần Mềm Cần Thiết (Tự động cài)
- `opkg` - Trình quản lý gói OpenWrt
- `git` - Tải mã nguồn từ GitHub
- `wget` / `curl` - Tải file trực tiếp
- `ca-certificates` - Chứng chỉ SSL

---

## 📦 Cài Đặt Nhanh

```bash
# 1. Cập nhật Entware
opkg update

# 2. Cài các gói hỗ trợ SSL
opkg install wget-ssl ca-certificates

# 3. Xóa thư mục cũ (nếu có) và Clone lại từ GitHub
rm -rf /opt/keenetic-tailscale-adguard
cd /opt
git clone [https://github.com/DKhoa25/keenetic-tailscale-adguard.git](https://github.com/DKhoa25/keenetic-tailscale-adguard.git)

# 4. Di chuyển vào thư mục, cấp quyền và chạy script
cd /opt/keenetic-tailscale-adguard
chmod +x install.sh
./install.sh
```
📖 Hướng Dẫn Chi Tiết
Các Bước Thực Hiện Của Script

    Kiểm Tra Môi Trường: Kiểm tra quyền root, xác định kiến trúc CPU, đảm bảo đủ dung lượng trống và kết nối internet.

    Backup Cài Đặt Cũ: Tự động backup thư mục /opt/keenetic-tailscale-adguard với timestamp trước khi cài đặt sạch.

    Cài Đặt Dependencies: Tự động cài đặt các gói cần thiết (git, wget, curl, ca-certificates).

    Tải Mã Nguồn: Clone từ GitHub, hỗ trợ fallback tải trực tiếp nếu clone thất bại kèm xác thực checksum.

    Cài Đặt Chính: Cài đặt Tailscale và AdGuard Home, cấu hình services và thiết lập auto-start.

    Kiểm Tra Sau Cài Đặt: Xác nhận services đang chạy, hiển thị thông tin cấu hình và log chi tiết.

⚙️ Cấu Hình Sau Cài Đặt
🔗 Cấu Hình Tailscale
# Khởi động Tailscale
/etc/init.d/tailscale start

# Đăng nhập và kết nối
tailscale up

# Kiểm tra trạng thái & danh sách thiết bị
tailscale status
tailscale status --peers

# Bắt đầu / Dừng Tailscale
tailscale up
tailscale down
```
🛡️ Cấu Hình AdGuard Home

    Truy cập Web Interface tại: http://[ROUTER_IP]:3000 (hoặc http://192.168.1.1:3000)

    Tài khoản mặc định: admin / admin (Đổi mật khẩu ngay sau khi đăng nhập lần đầu)

Cấu Hình DNS
# Set DNS mặc định cho router
uci set network.lan.dns="127.0.0.1"
uci commit network
/etc/init.d/network restart

# Hoặc cấu hình DHCP
uci set dhcp.@dnsmasq[0].noresolv="1"
uci set dhcp.@dnsmasq[0].resolvfile="/tmp/resolv.conf.auto"
uci set dhcp.@dnsmasq[0].server="127.0.0.1#5335"
uci commit dhcp
/etc/init.d/dnsmasq restart
```
Bộ Lọc Khuyến Nghị
[https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts](https://raw.githubusercontent.com/StevenBlack/hosts/master/hosts)
[https://raw.githubusercontent.com/AdAway/adaway.github.io/master/hosts.txt](https://raw.githubusercontent.com/AdAway/adaway.github.io/master/hosts.txt)
[https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/SpywareFilter/sections/tracking_servers.txt](https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/SpywareFilter/sections/tracking_servers.txt)
[https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/BaseFilter/sections/adservers.txt](https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/BaseFilter/sections/adservers.txt)
```
🔍 Xử Lý Sự Cố
Lỗi Thường Gặp & Giải Pháp

    Cannot connect to internet: Kiểm tra kết nối WAN, kiểm tra DNS (ping 8.8.8.8) và cấu hình mạng.

    No space left on device: Dọn dẹp bớt các gói không cần thiết (opkg remove), xóa log cũ hoặc mở rộng phân vùng /opt.

    Tailscale not starting: Kiểm tra lệnh /etc/init.d/tailscale status, tailscale up --help hoặc xem file log tại /var/log/tailscale.log.

    AdGuard Home không khởi động: Kiểm tra trạng thái service, kiểm tra port 3000 và 5335, hoặc reset database bằng lệnh:
rm -rf /opt/adguardhome/data/*.db
/etc/init.d/adguardhome restart
```
Lỗi sau khi update OpenWrt: Cài đặt lại gói và khởi động lại service:
opkg update && opkg install --force-reinstall tailscale adguardhome
/etc/init.d/tailscale restart && /etc/init.d/adguardhome restart
```
Kiểm Tra Log
# Log cài đặt
cat /var/log/keenetic-install/install_*.log

# Log Tailscale
logread | grep tailscale

# Log AdGuard Home
logread | grep adguardhome
```
🗑️ Gỡ Cài Đặt

Nếu muốn gỡ bỏ hoàn toàn công cụ khỏi hệ thống, chạy các lệnh sau:
# 1. Dừng services
/etc/init.d/tailscale stop
/etc/init.d/adguardhome stop

# 2. Xóa services khỏi init.d
rm /etc/init.d/tailscale
rm /etc/init.d/adguardhome

# 3. Xóa thư mục cài đặt
rm -rf /opt/keenetic-tailscale-adguard /opt/tailscale /opt/adguardhome

# 4. Xóa file cấu hình và gói cài đặt
rm -rf /etc/config/tailscale /etc/config/adguardhome
opkg remove tailscale adguardhome --autoremove

# 5. Xóa thư mục log
rm -rf /var/log/keenetic-install
```
☕ Ủng Hộ Tác Giả (Donate)

Nếu bạn thấy công cụ này hữu ích và muốn mời tác giả một ly cà phê, bạn có thể ủng hộ qua các kênh dưới đây:

    Quét mã QR (Ngân hàng):

    PayPal: paypal.me/DKhoa78

🤝 Đóng Góp

Chúng tôi rất hoan nghênh các đóng góp để cải thiện dự án!

    Fork repository

    Tạo branch mới (git checkout -b feature/amazing-feature)

    Commit thay đổi (git commit -m 'Add some amazing feature')

    Push lên branch (git push origin feature/amazing-feature)

    Tạo Pull Request

Báo Cáo Lỗi

Vui lòng tạo Issue trên GitHub kèm theo:

    Mô tả lỗi chi tiết

    Log file (/var/log/keenetic-install/install_*.log)

    Thông tin router (uname -a, opkg list-installed)

📄 Giấy Phép

Dự án được phân phối dưới giấy phép MIT License. Xem file LICENSE để biết thêm chi tiết.
🙏 Cảm Ơn

    Tailscale - VPN mesh đơn giản và an toàn

    AdGuard - Bảo vệ quyền riêng tư và chặn quảng cáo

    OpenWrt - Nền tảng router mã nguồn mở

    Keenetic - Router chất lượng cao

📞 Liên Hệ

    GitHub: @DKhoa25

    Telegram: @DKhoa78
