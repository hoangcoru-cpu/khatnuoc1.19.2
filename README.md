# TAN Thirst (Forge 1.19.2)

Chỉ gồm phần khát nước của Tough As Nails. **Mã này chưa được biên dịch hay chạy thử.**

## Build
Cần JDK 17 và mạng (lần đầu tải Forge khá lâu).

- Windows: `gradlew.bat build`
- Linux/macOS: `chmod +x gradlew && ./gradlew build`
- Hoặc đẩy lên GitHub: tab Actions sẽ build, tải jar ở mục Artifacts.

Jar nằm ở `build/libs/`, chép vào thư mục `mods` của Forge 1.19.2 (43.2 trở lên).

## Cách chơi
- Chai thủy tinh: nước đầm lầy/đảo nấm là nước bẩn, nơi khác là chai nước thường.
- Bình canteen (da, đồng, sắt, vàng, kim cương, netherite): chuột phải vào nước để đổ đầy, giữ chuột phải để uống.
- Máy lọc nước: nước vào ô trên, chất lọc vào ô dưới (cỏ, giấy, sỏi, cát, than củi, tinh thể prismarine, trái tim biển).
  Nước bẩn -> nước thường -> nước tinh khiết.
- Bộ thu nước mưa: hứng nước tinh khiết khi trời mưa hoặc tuyết.
- Nước ép: chai nước tinh khiết + đường + trái cây.
- Phù phép "Thanh lọc nước" cho bình canteen.

## Cấu hình
`<thế giới>/serverconfig/tanthirst-server.toml`.
Uống bằng tay (ngồi + tay không + chuột phải vào nước) mặc định BẬT. Muốn tắt: đặt `enable_hand_drinking = false`.

## Bản quyền
Texture, model và cơ chế lấy từ Tough As Nails (Adubbz, Forstride), bản gốc ghi "All Rights Reserved".
Chỉ dùng cá nhân, đừng đăng tải lại nếu chưa được tác giả cho phép.
