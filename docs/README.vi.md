<div align="center">

# VortexEx — Hệ Thống Sàn Giao Dịch White-Label & Động Cơ Thị Trường Tự Chủ

**Gương Dữ Liệu Thị Trường Tier-1 + Động Cơ Thị Trường Động Độc Quyền + Kiến Trúc Open-UI — triển khai sàn Spot & Futures 10 ngôn ngữ trên VPS Linux riêng chỉ trong 5 phút.**

[English](../README.md) · [繁體中文](README.zh-TW.md) · [简体中文](README.zh-CN.md) · [Русский](README.ru.md) · [Tiếng Việt](README.vi.md) · [Español](README.es.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Sandbox Miễn Phí](https://img.shields.io/badge/FREE_SANDBOX-Trải_Nghiệm_Trực_Tiếp-00c896?style=for-the-badge)](https://demo.vortexex.cymru)
[![Trang Chủ](https://img.shields.io/badge/TRIỂN_KHAI-vortexex.cymru-0ea5e9?style=for-the-badge)](https://vortexex.cymru)
[![Hợp Tác Đại Lý](https://img.shields.io/badge/ĐẠI_LÝ-Telegram_%40ANTolllo-26A5E4?style=for-the-badge)](https://t.me/ANTolllo)

</div>

---

## Sandbox Tương Tác Trực Tuyến Miễn Phí (`$0` — Không Cần Đăng Ký)

Trải nghiệm giao diện giao dịch 2 màn hình và trình mô phỏng thị trường token tùy chỉnh ngay trên trình duyệt (chỉ cung cấp bản sandbox trực tuyến trên web; không có gói tải về tự cài `$0`):

- **Sandbox Tương Tác 2 Màn Hình (`$0`)**: [https://demo.vortexex.cymru](https://demo.vortexex.cymru)
- **Cổng Sản Phẩm & Cấp Phép Tự Động**: [https://vortexex.cymru](https://vortexex.cymru)
- **Kênh Đại Lý / Agency Giá Sỉ**: [https://t.me/ANTolllo](https://t.me/ANTolllo)

> **Kiểm thử trực tiếp ngay bây giờ:**
> - Tạo token riêng với mã ticker và giá khởi điểm chỉ bằng 1 cú nhấp, tự động lấp đầy lịch sử nến K-line tức thì
> - Quan sát biểu đồ nến thời gian thực và sổ lệnh 15 cấp đồng bộ nguồn thị trường Tier-1 hàng đầu
> - Trải nghiệm lập lịch sóng đa giai đoạn, tạo râu nến cấp mili-giây và cơ chế Cân Bằng Thanh Khoản Long/Short Futures Tự Động

---

## Kiến Trúc Lợi Thế Cạnh Tranh Cốt Lõi

### 1. Gương Nguồn Thị Trường Tier-1 + Động Cơ Thị Trường Động Độc Quyền
Các nhà vận hành SMB và agency có thể mang lại trải nghiệm biểu đồ nến & sổ lệnh chuẩn sàn hạng nhất cho **70+ cặp Spot & Perpetual Futures** mà không cần khóa hàng triệu USD tiền ký quỹ thanh khoản. Kết hợp nguồn thanh khoản sàn lớn với **Động Cơ Thị Trường Động** độc quyền tích hợp **Cân Bằng Thanh Khoản Long/Short Futures Tự Động**, phát hành token tùy chỉnh, xem trước quỹ đạo 48 giờ và điều phối xu hướng đa giai đoạn.

### 2. Kiến Trúc Open-UI + Lõi Nhị Phân Đóng Bảo Mật Cao
- **100% Giao Diện Mã Nguồn Mở (Open-UI)**: Toàn bộ HTML/CSS/JS dạng văn bản gốc cho cả 3 giao diện (`frontend`, `frontend_admin`, `frontend_portal_admin`) tích hợp **10 ngôn ngữ bản địa tự nhiên** (`EN`, `ZH-TW`, `ZH-CN`, `JA`, `KO`, `RU`, `VI`, `ES`, `PT`, `TH`). Người mua và agency tự do tùy biến thương hiệu, bố cục không bị khóa công nghệ.
- **Lõi Nhị Phân Bảo Mật Cao (Closed-Core)**: Các dịch vụ khớp lệnh, quản trị rủi ro và động cơ thị trường được biên dịch bảo vệ bằng xác thực bản quyền mật mã Ed25519 cùng **thời gian ân hạn ngoại tuyến 7 ngày**.

### 3. Phân Quyền Thương Mại Cô Lập 4 Vai Trò
Thiết kế cho đội ngũ vận hành thực tế và nhân sự thuê ngoài mà không bao giờ làm lộ quyền tài chính hay kiểm soát lõi:

| Vai Trò | Mã Định Danh | Phạm Vi Quyền Hạn & Cô Lập Tuyệt Đối |
| :--- | :--- | :--- |
| **Siêu Quản Trị Chủ Sở Hữu** | `SUPER_ROOT` | Toàn quyền kiểm soát động cơ thanh khoản, số dư, ví/`xpub`, tham số rủi ro, tạm dừng hệ thống và tài khoản vận hành viên. |
| **Đối Tác Tiếp Thị / Affiliate** | `affiliate` | Theo dõi liên kết giới thiệu, cấp bậc hoa hồng, phân tích hệ thống tuyến dưới và tra cứu hiệu suất qua Telegram. |
| **Vận Hành Viên Site Thuê Ngoài** | `SITE_OPERATOR` | Sử dụng **Portal CMS 5 Tab Trực Quan Có Ảnh Chụp Hướng Dẫn** (logo, banner, thông báo, liên kết, SEO) + **hàng đợi duyệt KYC cô lập**. Tuyệt đối **không có quyền truy cập** số dư, ví hoặc tạm dừng hệ thống. |
| **Nhà Giao Dịch (Trader)** | `user` | Giao dịch Spot & Futures, nạp/rút đa chuỗi, thống kê danh mục và chuyển đổi nhanh 10 ngôn ngữ. |

### 4. Sinh Địa Chỉ Nạp `xpub` Chỉ Xem (Không Lưu Private Key Trên VPS)
Hỗ trợ tùy chọn **dẫn xuất địa chỉ nạp HD `xpub` chỉ xem (Watch-Only)** tự động cấp địa chỉ nạp riêng cho từng người dùng với **0 khóa riêng tư (private key) lưu trên VPS**, đồng thời tương thích hoàn toàn với cơ chế nhóm ví thủ công.

### 5. Triển Khai Docker Tự Phục Vụ Trong 5 Phút
Cài đặt tự động trên bất kỳ VPS Ubuntu 22.04 / 24.04 sạch nào trong ~5 phút — hỗ trợ cả mô hình **1 Máy Chủ (Single-Node)** và **2 Máy Chủ Cách Ly WireGuard (Air-Gapped)** (`DLC-C`).

---

## So Sánh Với Mã Nguồn Sàn PHP Truyền Thống

| Hạng Mục | Mã Nguồn PHP / Laravel Cũ | VortexEx Commercial Turnkey |
| :--- | :--- | :--- |
| **Thời gian triển khai** | 2–5 ngày gỡ lỗi PHP/Nginx thủ công | **~5 phút** bằng trình cài Docker tự phục vụ |
| **Trải nghiệm thị trường** | Crawl dễ lỗi, hay trắng màn hình nến | **Gương dữ liệu Tier-1** + **Động cơ thị trường động** (Cân bằng Long/Short Futures) |
| **Tùy biến giao diện** | Template rối rắm khó sửa | **100% Open-UI** (3 giao diện mở) + **Portal CMS 5 tab có ảnh hướng dẫn** |
| **Phân quyền đội ngũ** | Dùng chung 1 tài khoản admin | **Cô lập 4 vai trò thương mại** (`SUPER_ROOT`, `affiliate`, `SITE_OPERATOR`, `user`) |
| **An toàn ví nạp** | Lộ khóa riêng ví nóng trên máy chủ | **Dẫn xuất HD `xpub` chỉ xem** (0 private key trên VPS) + tương thích ví thủ công |
| **Đa ngôn ngữ** | 1 ngôn ngữ hoặc dịch máy lỗi | **10 ngôn ngữ bản địa chuẩn** xuyên suốt UI giao dịch, quản trị và bot |
| **Trải nghiệm di động** | Vướng duyệt App Store | Giao diện mobile chuẩn + **DLC-E** PWA toàn màn hình & iOS WebClip không cần ký |
| **Chủ quyền hạ tầng** | Phụ thuộc SaaS bên thứ 3 | **100% tự lưu trữ trên VPS Linux riêng** (1 node hoặc 2 node WireGuard) |

---

## Hệ Sinh Thái Mô-Đun V1 (Bản Cơ Sở + 6 DLC Doanh Nghiệp)

- **V1 Base (`base_exchange`)**: 70+ cặp chính từ nguồn Tier-1, trình cài Docker 5 phút, phân quyền 4 vai trò, Portal CMS 5 tab có ảnh hướng dẫn, nạp `xpub` / ví thủ công, 10 ngôn ngữ, kèm **cảnh báo nạp/rút Telegram 1 chiều**.
- **DLC-A — Động Cơ Thị Trường Động (`dynamic_engine`)**: Tạo token 1 chạm, lấp đầy lịch sử nến, xem trước 48 giờ, lập lịch sóng, tạo râu nến mili-giây và **Cân Bằng Thanh Khoản Long/Short Futures Tự Động** (có bản độc lập REST + WebSocket).
- **DLC-B — Trạm Chuyển Tiếp K-Line Tốc Độ Cao (`kline_hub`)**: Lưu đệm và phân phối K-line đa khung thời gian phía máy chủ, loại bỏ lỗi trắng biểu đồ theo khu vực.
- **DLC-C — Kiến Trúc 2 Node Cách Ly WireGuard (`dual_wg`)**: Tách biệt máy chủ biên và máy chủ lõi qua đường hầm WireGuard mã hóa, không mở cổng nghiệp vụ công khai trên máy lõi.
- **DLC-D — Bot Telegram Vận Hành & Affiliate Tương Tác (`tg_suite`)**: Lệnh điều hành 2 chiều, kiểm soát rủi ro khẩn cấp và bot tra cứu doanh số đại lý.
- **DLC-E — PWA Toàn Màn Hình + iOS WebClip Không Cần Ký (`pwa_webclip`)**: Ứng dụng màn hình chính mang thương hiệu riêng và trình tạo cấu hình Apple `.mobileconfig` không cần qua App Store.
- **DLC-F — Cổng Khớp Lệnh Tần Suất Cao (`high_freq_matching`)**: Giao diện chuẩn hóa độ trễ thấp để gắn động cơ khớp lệnh tùy chỉnh bên ngoài.

---

## Bảng Giá Thương Mại Minh Bạch (Thuê Bao Tháng & Mua Đứt V1)

Mọi gói đều là **bản quyền phần mềm tự phục vụ 100%** với giao hàng tự động tại [https://vortexex.cymru](https://vortexex.cymru).

### Sandbox Miễn Phí, Ưu Đãi Ra Mắt & 3 Gói Thuê Bao Hàng Tháng

| Gói Dịch Vụ | Giá | Mô-Đun & Phạm Vi Bao Gồm | Cập Nhật & Quyền Lợi V2 |
| :--- | :--- | :--- | :--- |
| **Sandbox Trực Tuyến Miễn Phí** | **`$0`** | Trải nghiệm trực tiếp trên trình duyệt tại [demo.vortexex.cymru](https://demo.vortexex.cymru) *(không có gói tải về `$0`)* | Đánh giá trực tuyến |
| **Ưu Đãi Theo Mùa / Ra Mắt** *(Khi mở)* | **`$99` (Tháng Đầu)** | Phạm vi gói Standard (`V1 Base` + cảnh báo TG 1 chiều + `DLC-A` + `DLC-B`). Giới hạn **1 lần/host hoặc domain**; **khấu trừ 100% khi nâng cấp mua đứt**. | Cập nhật bảo mật & ổn định L1 |
| **Standard Hàng Tháng** | **`$399 / tháng`** | **V1 Base** đơn node + cảnh báo nạp/rút Telegram 1 chiều + **DLC-A** (Động cơ thị trường & Cân bằng thanh khoản Futures) + **DLC-B** (Trạm K-Line tốc độ cao) | Cập nhật bảo mật & ổn định **L1** |
| **Pro Hàng Tháng** | **`$699 / tháng`** | Toàn bộ gói Standard + **DLC-D** (Bot Telegram tương tác Ops & Affiliate) + **DLC-E** (PWA toàn màn hình + iOS WebClip) | Cập nhật tăng trưởng **L2** + **Giảm 50% V2 DLC** |
| **Flagship VIP Hàng Tháng** | **`$999 / tháng`** | **Đủ cả 7 Mô-đun V1** (bổ sung **DLC-C** Cách ly 2 Node WireGuard + **DLC-F** Cổng khớp lệnh tần suất cao) | **L3 VIP Season Pass**: **tự động mở khóa toàn bộ V2 DLC tương lai** trong thời gian thuê bao + ưu tiên hỗ trợ tài liệu xử lý sự cố |

### Mua Đứt Trọn Đời V1 (`$2,800` Bản Base / `$8,100` V1 All-In)

Bản quyền tự lưu trữ vĩnh viễn, tặng **1 lần đổi máy chủ miễn phí mỗi 180 ngày** (đổi sớm tức thì chỉ **`$200`**):

| Mô-Đun / Gói V1 | Giá Mua Đứt | Ghi Chú |
| :--- | :--- | :--- |
| **V1 Base Exchange (`base_exchange`)** | **`$2,800`** | Sàn lõi, Open-UI, 4 vai trò, `xpub`, cảnh báo TG 1 chiều |
| **DLC-A (`dynamic_engine`)** | **`$1,500`** *(hoặc **`$800`** bản độc lập)* | Gói tích hợp sàn (`$1,500`) hoặc động cơ REST+WS độc lập (`$800`) |
| **DLC-B (`kline_hub`)** | **`$600`** | Trạm Chuyển Tiếp K-Line Tốc Độ Cao |
| **DLC-C (`dual_wg`)** | **`$900`** | Kiến Trúc 2 Node Cách Ly WireGuard |
| **DLC-D (`tg_suite`)** | **`$500`** | Bot Telegram Tương Tác Ops & Affiliate |
| **DLC-E (`pwa_webclip`)** | **`$600`** | PWA Toàn Màn Hình + iOS WebClip Không Cần Ký |
| **DLC-F (`high_freq_matching`)** | **`$1,200`** | Cổng Động Cơ Khớp Lệnh Tần Suất Cao |
| **Gói Mua Đứt Toàn Bộ V1 (V1 All-In)** | **`$8,100`** | Mở khóa vĩnh viễn toàn bộ 7 mô-đun V1 |

### Lộ Trình V2 DLC (Sắp Ra Mắt)
- **Staking / Earn DLC** — Kho gửi tiết kiệm linh hoạt & có kỳ hạn
- **Options DLC** — Mô-đun giao dịch quyền chọn ngắn hạn & tiêu chuẩn
- **New Chain Scanners** — Mở rộng trình quét nạp tự động cho các chuỗi mới
- *Chính sách mở khóa*: **Tự động mở khóa** cho thuê bao **`$999/tháng` Flagship VIP**; **giảm 50%** cho thuê bao **`$699/tháng` Pro**; mở bán tùy chọn dạng add-on cho chủ sở hữu **V1 Lifetime Buyout**.

---

## Quy Trình Tự Triển Khai 5 Phút & Cam Kết OPSEC

1. Chọn gói tại [https://vortexex.cymru](https://vortexex.cymru) và thanh toán tự động trên 6 mạng lưới (TRC20 / ERC20 / BEP20 / Solana / Polygon / Arbitrum).
2. Nhận ngay mã bản quyền (`LIC-XXXXX`), liên kết tải gói phát hành có chữ ký hiệu lực 24 giờ (kiểm tra SHA-256) và lệnh Docker 3 dòng cho Ubuntu 22.04 / 24.04 VPS.
3. **100% Giao Phần Mềm Tự Phục Vụ**: Không backdoor, không yêu cầu thông tin SSH, mật khẩu cơ sở dữ liệu hay khóa ví khách hàng. Đường dẫn quản trị tạo ngẫu nhiên (`/admin`, `/console` trả về `404`), tích hợp 7 ngày ân hạn bản quyền ngoại tuyến Ed25519.

**Chương trình Đại lý / Agency**: Tự do tùy biến 100% Open-UI dưới thương hiệu riêng với giá sỉ bản quyền và kênh đổi máy chủ/nâng cấp nhanh tại [@ANTolllo](https://t.me/ANTolllo).

<details>
<summary>Từ khóa liên quan</summary>

`sàn giao dịch white-label` · `cài đặt sàn docker 5 phút` · `động cơ thị trường động` · `cân bằng thanh khoản futures` · `nạp tiền xpub không private key` · `giao diện open-ui`

</details>
