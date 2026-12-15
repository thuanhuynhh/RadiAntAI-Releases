# RadiAnt AI Assistant • Windows x64

[**Tải RadiAntAI.exe**](https://github.com/thuanhuynhh/RadiAntAI-Releases/releases/latest/download/RadiAntAI.exe) · [Hướng dẫn tiếng Việt](HUONG-DAN.txt) · [Lịch sử phiên bản](https://github.com/thuanhuynhh/RadiAntAI-Releases/releases)

Lưu tệp EXE trong thư mục riêng và mở trực tiếp. Nếu đang dùng bản 0.1.x, đóng bản cũ và dùng tệp này từ lần tiếp theo. Không cần đăng nhập GitHub. Mỗi người tự cấu hình ChatGPT hoặc API key.

Mỗi lần mở, ứng dụng kết nối GitHub để kiểm tra bản phát hành ổn định. Nếu có bản mới, ứng dụng tải xuống, xác thực chữ ký Ed25519 và SHA-256 rồi mở bản mới. Nếu GitHub không khả dụng, ứng dụng dùng bản đã có. Các phiên bản mới nằm trong `%LOCALAPPDATA%\RadiAntAI\versions`. Hãy tiếp tục mở tệp EXE ban đầu. Tệp chưa ký Windows Authenticode.

Ứng dụng độc lập phục vụ nghiên cứu, không dùng để chẩn đoán hoặc điều trị. Chỉ dùng dữ liệu đã khử định danh và được phép xử lý. Việc kiểm tra phiên bản không gửi ảnh, ghi chú hay khóa OpenAI lên GitHub. Không đăng dữ liệu bệnh nhân hoặc thông tin đăng nhập trong Issues.

## Nhập nhanh từ RadiAnt 2026.1

NHẬP TỰ ĐỘNG TỪ RADIANT 2026.1
Mở RadiAntAI.exe một lần và để chạy, có thể thu nhỏ. Mở một ca trong RadiAnt, đặt con trỏ vào ảnh và nhấn rồi thả tổ hợp phím.
• Ctrl + Shift + F9 lấy ảnh hiện tại qua clipboard. Thao tác này thay nội dung clipboard.
• Ctrl + Shift + F10 lấy series hiện tại.
• Ctrl + Shift + F11 lấy tất cả series đang mở của cùng một lần chụp.
Không chuyển cửa sổ trong lúc RadiAnt mở Export. Ứng dụng chọn DICOM và thư mục tạm, tự xuất và nạp ảnh. Lựa chọn xuất gần nhất của RadiAnt có thể thay đổi. Chọn Ca mới hoặc thoát ứng dụng bình thường để dọn tệp tạm. Nếu ứng dụng bị buộc đóng, có thể còn thư mục RadiAntAI- trong %TEMP%. Cả hai ứng dụng nên chạy cùng mức quyền Windows. Nếu giao diện RadiAnt thay đổi, dùng cách thủ công bên dưới.
Thao tác nhập không tự gửi dữ liệu lên OpenAI. Xem trước, kiểm tra khử định danh và chọn gửi ảnh khi cần.
