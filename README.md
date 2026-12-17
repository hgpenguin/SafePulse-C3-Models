# SafePulse C3 · V2

[Xem đồng hồ đã lắp](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/Assembled.glb) · [Xem PCB và linh kiện](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/PCB.glb) · [Xem mô hình tách lớp](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/Exploded.glb)

**Cụm PCB đã lắp là 75 × 50 × 35 mm.** Các module và hai miệng USB nằm trong bốn mép bo. Khoang chính 76,6 × 52,2 × 35 mm chừa 0,8 mm mỗi bên theo chiều dài và 1,1 mm mỗi bên theo chiều rộng trước khi tính gờ đỡ. Thân đóng nắp 87,4 × 57,2 × 39,4 mm, tính cả tai dây và đầu nút là 87,4 × 74 × 40 mm. Vị trí từng module và lỗ bắt vẫn là ước lượng theo ảnh.

Nhìn mặt OLED với cổng ESP32-C3 hướng lên trên. Hai nút trắng gắn vào mặt trong nắp, HỦY bên trái và SOS bên phải. Mỗi nút có hai dây xuống bo. Xoay PCB để xem mạch sạc TP4056, MAX30102 và pin ở mặt dưới. Trong 3DViewer.net, chọn biểu tượng mắt bên cạnh tên linh kiện để ẩn hoặc hiện chi tiết.

**Mặt hiển thị OLED cách mặt dưới mắt MAX30102 đúng 35 mm.** Lòng vỏ cao 35 mm. Đáy dày 2 mm và nắp dày 2,4 mm, nên vỏ cao 39,4 mm, tính cả đầu nút là 40 mm. Mắt quang nằm trong cửa đáy 20 × 15 mm, lùi 2 mm so với mặt ngoài. Cần thử độ tiếp xúc trên cổ tay trước khi chốt đáy.

Cửa OLED thông suốt 28 × 17 mm, mép vát ngoài 30 × 19 mm. Cửa MAX30102 thông suốt 20 × 15 mm, bo góc R1. Tâm cách mép PCB phía pin 36,5 mm và cách hai cạnh theo chiều rộng 25 mm. Mép cửa cách mép bo phía pin 26,5 mm, phía đối diện 28,5 mm, hai phía còn lại 17,5 mm. Các số 28, 30, 19 và 20 mm được hiểu là khoảng cách từ mép PCB tới vùng cần để hở 17 × 11 mm. Cửa bao cả hai cách đặt cạnh 19 và 20 mm, chừa thêm 1,5 mm ở mỗi phía theo đường thẳng. Bo con 20,3 × 15,2 mm nằm bên trong vỏ.

Tạm chia theo ảnh thành 20,9 mm từ mặt trên PCB lên OLED, PCB dày 1,6 mm và 12,5 mm từ mặt dưới PCB xuống mắt quang. Đế cắm 7 chân tạo khoảng cách 9,4 mm giữa bo chính và bo MAX30102. OLED đặt trên bốn trụ của nắp, cao hơn các module còn lại, dùng cáp mềm 4 dây. Vị trí trụ, chiều cao đế và đầu cắm cần đối chiếu với linh kiện thật.

| Linh kiện | Kích thước trong mô hình |
| --- | --- |
| PCB chính | 75 × 50 mm, dày giả định 1,6 mm |
| Cụm PCB gồm các module | 75 × 50 × 35 mm |
| OLED SSD1306 | 0,96 inch, vùng hiển thị 21,8 × 10,9 mm |
| MAX30102 | 20,3 × 15,2 × 1,6 mm |
| GY-521 / MPU6050 | 20,3 × 15,6 × 1,6 mm, hai lỗ Ø3 mm cách tâm 15,3 mm |
| Còi MH-FMD | Bo 33 × 13,5 mm, còi Ø12 mm, cụm cao 12 mm |
| Motor rung 1027 | Bo 23 × 21 mm, motor Ø10 × 2,7 mm, cụm cao 5 mm |
| ESP32-C3 SuperMini | Kích thước bo ước tính 18 × 22,6 mm |
| Mạch sạc TP4056 | Bo ước tính 18 × 29 mm, cửa cáp 18 × 8,4 mm ở cạnh gần hai nút |
| Hai công tắc | Thân ước tính Ø6,1 × 4 mm, đầu trắng Ø4,2 mm, tâm cách nhau 21,5 mm |
| Pin LiPo HCD 602040-450 | 41,6 × 20,8 × 5,8 mm, ước lượng theo ảnh mặt dưới của bo đã lắp |

**Bản in thử.** Đối chiếu thân và hành trình công tắc, độ dày mạch sạc, đầu cáp và chiều cao linh kiện với bo thật trước khi in. In 1 thân, 1 nắp và 2 miếng giữ. Lắp nút từ phía trong nắp rồi cố định mỗi nút bằng 1 miếng giữ có rãnh thoát dây. Mô hình tách lớp kéo dài dây để minh họa. Các đường dây chỉ thể hiện cách đi dây cơ khí.

[Cụm CAD (STEP)](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/SafePulse_V2.step) · [Thân vỏ (STL)](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/02_body.stl) · [Nắp (STL)](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/03_lid.stl) · [Miếng giữ nút, in 2 chiếc (STL)](https://3dviewer.net/#model=https://raw.githubusercontent.com/hgpenguin/SafePulse-C3-Models/main/V2/04_retainer_print_twice.stl)
