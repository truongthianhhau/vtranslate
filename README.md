# VTranslate – Đa ngôn ngữ cho WordPress

Website đa ngôn ngữ tự dịch, không cần API key.

- Google Translate (Miễn phí) dịch trên máy chủ và lưu bản dịch: sửa tay được, tốt cho SEO.
- Lưu sẵn trang đã dịch nên tải nhanh; dịch cả nội dung tải sau (giỏ hàng, popup).
- URL riêng cho từng ngôn ngữ (/en/, /ko/…), hreflang, canonical, sitemap, og:locale.
- Trình dịch trực quan, danh sách bản dịch, bộ chuyển ngôn ngữ (shortcode, nút nổi, menu).
- Tự cập nhật từ mục **Releases** của repo này.

## Cài đặt

1. Tải file `vtranslate-x.y.z.zip` ở mục [Releases](https://github.com/truongthianhhau/vtranslate/releases/latest).
2. WordPress → Plugins → Thêm Plugin → Tải plugin lên → chọn file zip → Cài đặt → Kích hoạt.
3. VTranslate → Ngôn ngữ: chọn ngôn ngữ cần dịch.

Yêu cầu: WordPress 6.0+, PHP 7.4+.

## Cập nhật

Khi có Release mới, WordPress hiện nút **Cập nhật ngay** như plugin thường.
Bấm “Kiểm tra cập nhật” trong danh sách plugin để kiểm tra ngay.

## Phát hành bản mới

1. Tăng `Version` trong `vtranslate.php`.
2. Tạo Release mới, tag `vX.Y.Z` (vd `v2.4.1`), đính kèm file `vtranslate-X.Y.Z.zip`
   (trong zip có thư mục `vtranslate/`).
