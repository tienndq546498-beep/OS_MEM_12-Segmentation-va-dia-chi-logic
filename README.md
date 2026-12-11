```
OS_MEM_12_Segmentation/
├── README.md                          # Hướng dẫn cài đặt, chạy app, đặc tả CSV, lệnh tái lập
├── requirements.txt                   # cài đặt đúng phiên bản môi trường chỉ với một lệnh
├── .gitignore                         # Bỏ qua file build, môi trường ảo, file tạm
│
├── source/
│   ├── core/                          # Lõi thuần thuật toán — KHÔNG import thư viện GUI
│   │   ├── models.*                   # Segment, AccessRequest, TraceEntry, SimulationSummary
│   │   ├── csv_parser.*               # Đọc metadata + CSV, xử lý UTF-8 BOM
│   │   ├── validator.*                # Kiểm tra 3 lớp, trả danh sách lỗi kèm dòng/cột
│   │   ├── overlap_detector.*         # Phát hiện chồng lấn O(S^2) và O(S log S)
│   │   ├── mmu_engine.*               # Dịch địa chỉ 4 chốt chặn (Linear Search & Hash Lookup)
│   │   ├── csv_exporter.*             # Xuất _trace.csv và _summary.csv
│   │   └── benchmark_runner.*         # Chạy đo hiệu năng tách biệt khỏi GUI
│   ├── gui/                           # Lớp giao diện Desktop Windows
│   │   ├── main_window.*              # Màn hình chính, menu nạp/xuất CSV, hộp thoại lỗi
│   │   ├── pipeline_view.*            # Trực quan hóa đường ống MMU chạy từng bước (Step)
│   │   ├── memory_map_view.*          # Bản đồ RAM vật lý, tô vùng phân đoạn & cảnh báo overlap
│   │   ├── summary_panel.*            # Bảng thống kê & biểu đồ tỷ lệ lỗi / hiệu năng
│   │   └── worker.*                   # Luồng nền chạy tác vụ lớn tránh treo UI
│   ├── tests/
│   │   ├── unit/                      # Test từng hàm: parser, validator, overlap, MMU
│   │   ├── integration/               # Test trọn luồng CSV -> Core -> Export -> Đối chiếu Oracle
│   │   └── performance/               # Script chạy benchmark theo nhiều cỡ S và M
│   └── main.*                         # Điểm khởi chạy ứng dụng GUI
|   └── cli.*                          # Điểm khởi chạy dòng lệnh (batch run / auto-test)
│
├── input/
│   ├── golden/                        # 01_textbook.csv, 02_boundary.csv, 03_precedence.csv, 04_protection_overlap.csv
│   ├── invalid/                       # empty.csv, header_only.csv, bad_type.csv, negative_limit.csv, dup_seg.csv
│   └── benchmark/                     # generator.* (sinh kịch bản theo random_seed cố định) + config mẫu
│
├── output/
│   ├── golden_expected/               # Đáp án tính tay (Oracle) của bộ input/golden/
│   ├── golden_actual/                 # Kết quả _trace.csv và _summary.csv xuất ra từ chương trình
│   └── benchmark_results/             # Bảng số liệu đo hiệu năng (.csv) và biểu đồ (.png) đưa vào báo cáo
│
└── report/
    ├── docs/                          # Đặc tả Tuần 1, Pseudocode & Flowchart Tuần 2, Test Plan (Markdown)
    ├── final_report.pdf               # Báo cáo chính thức 8–12 trang (không tính bìa, phụ lục)
    ├── slides.pdf                     # Slide bảo vệ ngắn
    └── video_demo.md                  # Kịch bản quay & link video công khai ```
