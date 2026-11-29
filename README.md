<p align="center">
  <img src="docs/images/readme/cover.png" alt="Mạch — Logic Lab: minh họa đường ống và các ô đèn" width="100%">
</p>

<h1 align="center">Mạch · Logic Lab</h1>

<p align="center">
  <strong>Chơi puzzle. Khám phá cách máy tìm lời giải.</strong><br>
  Pipes và Light Up (Akari) với DFS, Greedy Best-First và gợi ý theo bảng đang chơi.
</p>

<p align="center">
  <a href="https://github.com/AIVIETNAM-AIO-LeWann/Intro-ai-logic-puzzles_BTL1/actions/workflows/tests.yml"><img src="https://img.shields.io/github/actions/workflow/status/AIVIETNAM-AIO-LeWann/Intro-ai-logic-puzzles_BTL1/tests.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=Tests" alt="Trạng thái kiểm thử trên main"></a>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.10 trở lên">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

<p align="center">
  <a href="#-chạy-trên-máy">Chạy ứng dụng</a> ·
  <a href="#-hai-bài-toán-một-không-gian-thực-hành">Khám phá</a> ·
  <a href="#-quan-sát-máy-tìm-lời-giải">Demo tìm kiếm</a> ·
  <a href="output/pdf/BTL1_Bao_cao.pdf">Báo cáo PDF</a>
</p>

Ứng dụng thực hành cho **Bài tập lớn 1 — Nhập môn AI**, kết hợp chơi trực tiếp, quan sát quá trình tìm kiếm và đo hiệu năng giải thuật. Phần giải bài toán chạy bằng Python; giao diện web dùng HTML, CSS và JavaScript thuần.

| 🧩 Trò chơi | 🔎 Giải thuật | 🎮 Màn có sẵn | 📊 Bộ benchmark |
| :---: | :---: | :---: | :---: |
| Pipes · Light Up | DFS · Greedy Best-First | 8 màn, mỗi game 4 màn | 26 input × 2 giải thuật |

## 🚀 Chạy trên máy

Cần **Git** và **Python 3.10+**. Chạy local không cần cài thêm thư viện Python hoặc build frontend.

```bash
git clone https://github.com/AIVIETNAM-AIO-LeWann/Intro-ai-logic-puzzles_BTL1.git
cd Intro-ai-logic-puzzles_BTL1
python app.py
```

Mở **[http://127.0.0.1:8765](http://127.0.0.1:8765)** trên trình duyệt. Giữ terminal mở; nhấn `Ctrl+C` để dừng server.

<details>
<summary><strong>Windows, macOS/Linux và xử lý lỗi khởi chạy</strong></summary>

- **Windows:** nếu không nhận lệnh `python`, dùng `py -3 app.py` hoặc chạy `.\start.ps1` trong PowerShell.
- **macOS/Linux:** dùng `python3 app.py`.
- **Cổng đang bận:** chạy `python app.py --port 8766`, rồi mở `http://127.0.0.1:8766`.
- **Sau khi cập nhật code:** khởi động lại server và tải lại trang bằng `Ctrl+F5`.

Ứng dụng cần API Python: hãy mở địa chỉ server ở trên, thay vì mở trực tiếp `web/index.html` hoặc dùng Live Server.

</details>

## 🧩 Hai bài toán, một không gian thực hành

<table>
  <tr>
    <th width="50%">Pipes · Kết nối</th>
    <th width="50%">Light Up · Thắp sáng</th>
  </tr>
  <tr>
    <td><img src="docs/images/pipes.png" alt="Giao diện chơi Pipes với lưới ống 6 × 6" width="100%"></td>
    <td><img src="docs/images/lightup.png" alt="Giao diện chơi Light Up với lưới 7 × 7 và các ô số" width="100%"></td>
  </tr>
  <tr>
    <td>Xoay các mảnh ống thành <strong>một mạng duy nhất</strong>, khớp mọi đầu nối, không đầu hở hoặc vòng kín.</td>
    <td>Đặt đèn để <strong>chiếu sáng mọi ô trắng</strong>, thỏa số đèn quanh ô số và không để hai đèn chiếu vào nhau.</td>
  </tr>
</table>

| Thao tác | Pipes | Light Up |
| --- | --- | --- |
| Nhấn trái / Enter / Space | Xoay thuận chiều kim đồng hồ | Đặt hoặc bỏ đèn |
| Nhấn phải / Shift + Enter | Xoay ngược chiều kim đồng hồ | Đặt hoặc bỏ dấu × |
| Phím mũi tên | Di chuyển giữa các ô | Di chuyển giữa các ô |
| Ctrl + Z / Ctrl + Shift + Z | Hoàn tác / làm lại | Hoàn tác / làm lại |

**Gợi ý từ chính bảng của bạn.** Máy giữ hướng các ô Pipes đã chỉnh, hoặc giữ đèn và dấu × của Light Up để tìm bước tiếp theo. Khi các lựa chọn mâu thuẫn, máy tìm phương án sửa và giải thích trước. Bảng chỉ đổi khi bạn bấm **Áp dụng**; thao tác đó vẫn có thể hoàn tác.

Tiến độ được lưu trên trình duyệt. Mỗi màn có thông báo hoàn thành, số nước đi và thời gian chơi; luật chi tiết nằm trong nút **Cách chơi**.

## 🔎 Quan sát máy tìm lời giải

<p align="center">
  <img src="docs/images/demo.png" alt="Demo Greedy: bảng lời giải Pipes, thống kê tìm kiếm và các nút điều khiển phát lại" width="820">
</p>

- Chọn **DFS** hoặc **Greedy Best-First**, tiến/lùi từng trạng thái, kéo thanh chọn hoặc phát tự động.
- Xem hoạt ảnh xoay ống và bảng lời giải mà vẫn giữ nguyên bảng đang chơi.
- Chọn **giữ nguyên các lựa chọn** hoặc **cho phép sửa nước đã đi**.
- Theo dõi số trạng thái đã xét, frontier lớn nhất, thời gian tìm kiếm và heuristic.

Demo phát lại tối đa **350 trạng thái đầu đã xét** sau khi máy trả kết quả. Hai trạng thái liên tiếp có thể thuộc các nhánh khác nhau; đây là lịch sử xét trạng thái. DFS và Greedy dùng chung mô hình, thứ tự chọn biến và quy tắc cắt nhánh. Cả hai tìm lời giải hợp lệ, không bảo đảm ít thao tác nhất. [Đọc thiết kế →](docs/DESIGN.md)

## 🛠️ Công nghệ và cấu trúc

| Thành phần | Hiện thực |
| --- | --- |
| Giao diện | HTML, CSS, JavaScript modules, SVG và Web Animations API |
| Máy chủ local | Python `http.server`, API JSON |
| Bộ giải | DFS dùng stack; Greedy dùng heap ưu tiên theo heuristic |
| Lưu tiến độ | `localStorage` trong trình duyệt |
| Triển khai | WSGI + Gunicorn trên Linux; có cấu hình [Render](render.yaml) |
| Kiểm tra | Python `unittest`, kiểm tra JavaScript bằng Node.js, Playwright tùy chọn |

```text
├── app.py                  # Khởi chạy web local
├── logic_lab/
│   ├── games/              # Luật Pipes và Light Up
│   ├── search.py           # Bộ máy DFS / Greedy
│   ├── service.py          # Kiểm tra, giải và gợi ý
│   └── http_api.py         # Định tuyến API và tài nguyên web
├── web/                    # Giao diện và hoạt ảnh
├── inputs/                 # Ví dụ bài toán JSON
├── tests/                  # Kiểm thử luật, API và giao diện
├── benchmark.py            # Đo thời gian và bộ nhớ
├── results/                # Kết quả JSON / CSV
├── docs/                   # Thiết kế, thực nghiệm và ảnh giao diện
└── output/                 # Báo cáo PDF, slide và gói nộp
```

## 🧪 Kiểm thử và thực nghiệm

Chạy bộ kiểm thử Python:

```bash
python -m unittest discover -s tests -v
```

Đo lại 26 input bằng hai giải thuật, 7 mẫu thời gian mỗi tổ hợp:

```bash
python benchmark.py --repeat 7 --suite extended --output tmp/benchmark.json
```

Thời gian và bộ nhớ được đo trong hai lượt riêng. `peak_python_kib` là đỉnh cấp phát Python được theo dõi **trong search**, không phải tổng RAM tiến trình; phép đo loại trừ khởi tạo bài toán, UI, HTTP và trace. Kết quả `limit` nghĩa là chạm ngân sách và chưa có kết luận về nghiệm.

[Bảng so sánh đã lưu](docs/BENCHMARK.md) · [Dữ liệu JSON](results/benchmark.json) · [Dữ liệu CSV](results/benchmark.csv) · [Kết quả QA](docs/QA_RESULTS.md)

<details>
<summary><strong>Kiểm tra JavaScript và trình duyệt (tùy chọn)</strong></summary>

Cần Node.js để chạy đối chiếu luật và kiểm tra các luồng frontend:

```bash
node tests/check_frontend.mjs
```

Kiểm tra trình duyệt thật cần Playwright và Chromium:

```bash
npm install --no-save playwright
npx playwright install chromium
node tests/check_browser.mjs
```

Nếu Python không nằm trong PATH, đặt biến môi trường `PYTHON` thành đường dẫn trình thông dịch. Bộ kiểm tra trình duyệt còn nhận `PLAYWRIGHT_MODULE`, `CHROMIUM_EXECUTABLE` và `BROWSER_OUTPUT`; ảnh mặc định lưu ở `tmp/browser`. Các công cụ này không bắt buộc để chơi hoặc chạy solver.

</details>

<details>
<summary><strong>Giải từ terminal và dùng input riêng</strong></summary>

```bash
python -m logic_lab --level pipes-5 --algorithm dfs --trace 20
python -m logic_lab --input inputs/examples.json --algorithm greedy --output tmp/custom.json
python -m logic_lab --list --output tmp/playable.json
```

Input nhận một bài hoặc danh sách bài JSON, gồm `id`, `game`, `rows`, `cols` và `tiles` cho Pipes hoặc `board` cho Light Up. Không cần cung cấp đáp án. Xem [input mẫu](inputs/examples.json). CLI xuất JSON; mã thoát `0` khi đã kết luận `solved`/`unsat`, `2` khi có `limit` hoặc lỗi tham số.

Benchmark cũng hỗ trợ `--suite playable` để đo 8 màn có sẵn và `--input inputs/examples.json` để đo bộ riêng.

</details>

## 📚 Báo cáo và tài liệu

| Tài liệu | Nội dung |
| --- | --- |
| [Báo cáo PDF](output/pdf/BTL1_Bao_cao.pdf) · [Nguồn báo cáo](docs/REPORT.md) | Mô hình bài toán, giải thuật, hiện thực và đánh giá |
| [PowerPoint](output/presentation/BTL1_Thuyet_trinh.pptx) · [Slide PDF](output/presentation/BTL1_Thuyet_trinh.pdf) | Tài liệu thuyết trình |
| [Thiết kế hệ thống](docs/DESIGN.md) | Biểu diễn trạng thái, heuristic, cơ chế gợi ý và API |
| [Checklist giao diện](docs/MANUAL_QA.md) | Các tình huống kiểm tra thủ công |
| [Hướng dẫn nộp và demo](docs/SUBMISSION.md) · [Gói ZIP](output/BTL1_submission.zip) | Chuẩn bị tài liệu và chạy trên máy người chấm |

Luật tham khảo: [Pipes](https://www.puzzle-pipes.com/) · [Light Up](https://www.puzzle-light-up.com/). Các màn trong ứng dụng được tạo riêng và có thể có nhiều lời giải.
