# OS_MEM_12 — Mô phỏng Segmentation và Địa chỉ Logic

Ứng dụng Desktop GUI mô phỏng cơ chế **Phân đoạn bộ nhớ (Segmentation)**, dịch địa chỉ logic sang địa chỉ vật lý qua 4 chốt chặn MMU, phát hiện **Segmentation Fault** và trực quan hóa bảo vệ vùng nhớ.

## 1. Kiến trúc & Công nghệ

* **Ngôn ngữ:** Python 3.11+
* **Giao diện Desktop:** PySide6 (Event-driven Desktop GUI)
* **Biểu đồ & Kiểm thử:** Matplotlib, Pytest
* **Kiến trúc MVC tách lớp:**
  * `source/core/` (**Model / Core Engine**): Thuần logic thuật toán MMU, đọc/kiểm tra/xuất CSV, phát hiện chồng lấn và benchmark. **Không import bất kỳ thư viện GUI nào.**
  * `source/gui/` (**View + Controller**): Hiển thị đường ống dịch địa chỉ từng bước, bản đồ RAM vật lý, thống kê lỗi và điều phối tác vụ nền (`worker.py`).

## 2. Cấu trúc Repository
```
OS_MEM_12_Segmentation/
├── README.md                          # Hướng dẫn cài đặt, chạy app, đặc tả CSV, lệnh tái lập
├── requirements.txt                   # cài đặt đúng phiên bản môi trường chỉ với một lệnh
├── pytest.ini                         # Cấu hình pythonpath = source cho pytest
├── .gitignore                         # Bỏ qua file build, môi trường ảo, file tạm
│
├── source/
|   ├── __init__.py
│   ├── core/                       # Lõi thuần thuật toán — KHÔNG import thư viện GUI
|   |   ├── __init__.py
│   │   ├── models.py                  # Segment, AccessRequest, TraceEntry, SimulationSummary
│   │   ├── csv_parser.py              # Đọc metadata + CSV, xử lý UTF-8 BOM
│   │   ├── validator.py               # Kiểm tra 3 lớp, trả danh sách lỗi kèm dòng/cột
│   │   ├── overlap_detector.py        # Phát hiện chồng lấn O(S^2) và O(S log S)
│   │   ├── mmu_engine.py              # Dịch địa chỉ 4 chốt chặn (Linear Search & Hash Lookup)
│   │   ├── csv_exporter.py            # Xuất _trace.csv và _summary.csv
│   │   └── benchmark_runner.py        # Chạy đo hiệu năng tách biệt khỏi GUI
│   ├── gui/                        # Lớp giao diện Desktop Windows
│   │   ├── __init__.py
│   │   ├── controller.py              # Điều phối sự kiện giữa View và Core
│   │   ├── main_window.py             # Màn hình chính, menu nạp/xuất CSV, hộp thoại lỗi
│   │   ├── pipeline_view.py           # Trực quan hóa đường ống MMU chạy từng bước (Step)
│   │   ├── memory_map_view.py         # Bản đồ RAM vật lý, tô vùng phân đoạn & cảnh báo overlap
│   │   ├── summary_panel.py           # Bảng thống kê & biểu đồ tỷ lệ lỗi / hiệu năng
│   │   └── worker.py                  # Luồng nền chạy tác vụ lớn tránh treo UI
│   ├── tests/
│   │   ├── unit/                      # Test từng hàm: parser, validator, overlap, MMU
│   │   ├── integration/               # Test trọn luồng CSV -> Core -> Export -> Đối chiếu Oracle
│   │   └── performance/               # Script chạy benchmark theo nhiều cỡ S và M
│   |── main.py                        # Điểm khởi chạy ứng dụng GUI
|   └── cli.py                         # Điểm khởi chạy dòng lệnh (batch run / auto-test)
│
├── input/
│   ├── golden/                        # 01_textbook.csv, 02_boundary.csv, 03_precedence.csv, 04_protection_overlap.csv
│   ├── invalid/                       # empty.csv, header_only.csv, bad_type.csv, negative_limit.csv, dup_seg.csv
│   └── benchmark/                     # generator.* (sinh kịch bản theo random_seed cố định) + config mẫu
│       ├── generator.py               
│       ├── configs.json
│       └── generated/                 # File CSV lớn sinh tự động (thêm vào file .gitignore ,chỉ giữ lại một file trống hoặc .gitkeep để duy trì cấu trúc thư mục nhằm tránh làm phình to dung lượng repository )
│
├── output/
│   ├── golden_expected/               # Đáp án tính tay (Oracle) của bộ input/golden/
│   ├── golden_samples/                #  Mẫu _trace.csv & _summary.csv đã chốt
│   └── benchmark_results/             # Bảng số liệu đo hiệu năng (.csv) và biểu đồ (.png) đưa vào báo cáo
│   └── golden_actual/                 # Kết quả sinh lại mỗi lần chạy test/CLI (thêm vào file .gitignore ,chỉ giữ lại một file trống hoặc .gitkeep để duy trì cấu trúc thư mục nhằm tránh làm phình to dung lượng repository )
│
└── report/
    ├── docs/                          # Đặc tả Tuần 1, Pseudocode & Flowchart Tuần 2, Test Plan (Markdown)
    ├── final_report.pdf               # Báo cáo chính thức 8–12 trang (không tính bìa, phụ lục)
    ├── slides.pdf                     # Slide bảo vệ ngắn
    └── video_demo.md                  # Kịch bản quay & link video công khai 
