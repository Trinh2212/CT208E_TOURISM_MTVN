# Bản đồ Du lịch Miền Tây Nam Bộ - Tìm kiếm Đa phương thức

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-ViT%20%2B%20PhoBERT-EE4C2C?logo=pytorch&logoColor=white)

Ứng dụng web bản đồ số tích hợp tìm kiếm đa phương thức cho các địa điểm du lịch khu vực miền Tây Nam Bộ. Người dùng có thể tìm địa điểm bằng **tên gọi**, **mô tả tự nhiên tiếng Việt**, **hình ảnh thực tế** hoặc **kết hợp đồng thời hình ảnh và văn bản**, kết hợp lọc địa giới hành chính và khám phá trực quan trên bản đồ tương tác.

---

## Giao diện ứng dụng

| Trang khám phá & Bản đồ số | Tìm kiếm đa phương thức | Trang chi tiết địa điểm |
| :---: | :---: | :---: |
| ![Trang khám phá và bản đồ số](assets/preview-home.png) | ![Kết quả tìm kiếm đa phương thức](assets/preview-multimodal.png) | ![Trang chi tiết địa điểm](assets/preview-detail.png) |

---

## Tính năng chính

- **Tìm kiếm 4 chế độ tự động:**
  - **Tìm theo tên địa điểm (`name`):** Ưu tiên kiểm tra trước khi truy vấn chỉ có văn bản. Hỗ trợ tìm không dấu, tên gọi khác (`other_names`) và sai chính tả nhẹ bằng RapidFuzz (ngưỡng `85.0`) trực tiếp trên MongoDB mà không cần gọi suy luận AI.
  - **Tìm bằng văn bản (`text`):** Chuẩn hóa Unicode, tách từ tiếng Việt bằng VnCoreNLP, trích xuất vector ngữ nghĩa bằng PhoBERT (`vinai/phobert-base`) và truy vấn tương đồng Cosine trên kho chỉ mục mô tả FAISS.
  - **Tìm bằng hình ảnh (`image`):** Trích xuất đặc trưng thị giác bằng Vision Transformer (`google/vit-base-patch16-224`) và truy vấn trên kho chỉ mục ảnh FAISS. Hỗ trợ định dạng `JPEG`, `MPO`, `PNG`, `WEBP`, `GIF` (tối đa `10 MB`).
  - **Tìm đa phương thức (`multimodal`):** Kết hợp đồng thời hình ảnh và mô tả văn bản bằng cơ chế chuẩn hóa Min-Max và **Pair-level Late Fusion** (trọng số `0.5 - 0.5`) trên kho cặp hình ảnh - chú thích.
- **Gom điểm và giải thích kết quả:** Gom điểm theo từng địa điểm bằng toán tử cực đại (`MAX`), xếp hạng Top-3 địa điểm phù hợp nhất và hiển thị kèm **bằng chứng khớp** (đoạn mô tả hoặc hình ảnh - chú thích khớp nhất).
- **Bản đồ số tương tác & Bộ lọc 2 giai đoạn địa giới:**
  - Hiển thị ghim vị trí trực quan trên nền OpenStreetMap (Leaflet), đồng bộ chọn giữa danh sách kết quả và bản đồ.
  - Lọc theo **địa giới trước sáp nhập** (`former`, 12 tỉnh/thành) hoặc **sau sáp nhập** (`current`, 5 đơn vị hành chính) và **8 loại hình du lịch**.
- **Trang chi tiết địa điểm:** Hiển thị tên chính thức, nhãn loại hình du lịch, danh sách tên gọi khác, lưới ảnh nổi bật cùng thư viện ảnh đầy đủ có chế độ xem phóng to (Lightbox), phần mô tả chi tiết (hỗ trợ xem thêm/thu gọn) và khung vị trí tích hợp bản đồ mini hiển thị địa chỉ hai giai đoạn cùng nút xem tọa độ trực tiếp.

---

## Công nghệ sử dụng

| Tầng | Công nghệ |
| :--- | :--- |
| **Frontend** | React 19, Vite 7, React Router 7, Leaflet, React-Leaflet, Lucide React |
| **Backend** | Python 3.10+, Flask 3.1, PyMongo, JSON Schema, RapidFuzz, python-dotenv |
| **AI & Vector Search** | PyTorch, Transformers (`google/vit-base-patch16-224`, `vinai/phobert-base`), `py_vncorenlp`, FAISS (`faiss-cpu`), NumPy, Pillow |
| **Lưu trữ** | MongoDB, FAISS (`IndexFlatIP`) |

---

## Cấu trúc thư mục

```text
MTVN/
├── assets/                    # Ảnh minh họa giao diện cho README
├── backend/
│   ├── data/                  # Danh mục tỉnh/thành (provinces.json) và loại hình (tourism_types.json)
│   ├── routes/api.py          # Định nghĩa REST API endpoints (/api/*)
│   ├── schemas/               # Định nghĩa JSON Schema cho các collection MongoDB
│   ├── scripts/               # Công cụ CLI khởi tạo DB, nạp và kiểm tra dữ liệu
│   │   ├── init_db.py
│   │   ├── import_dataset.py
│   │   └── validate_data.py
│   ├── services/              # Nghiệp vụ tìm kiếm (search.py), dữ liệu (tourism.py), ảnh (images.py)
│   ├── app.py                 # Flask application factory
│   ├── config.py              # Đọc và kiểm tra cấu hình từ backend/.env
│   ├── database.py            # Quản lý kết nối MongoDB
│   ├── .env.example           # Mẫu file biến môi trường
│   └── requirements.txt       # Danh sách thư viện Python
├── frontend/
│   ├── src/
│   │   ├── components/        # Bản đồ Leaflet, thanh tìm kiếm, bộ lọc, thẻ kết quả
│   │   ├── context/           # SearchContext quản lý trạng thái tìm kiếm/lọc
│   │   ├── pages/             # SearchPage (/), PlaceDetailPage (/places/:placeId), AboutPage (/about)
│   │   ├── services/          # API client (placesService.js) và kiểm tra ảnh (imageValidation.js)
│   │   └── styles/            # CSS giao diện
│   ├── package.json
│   └── vite.config.js         # Proxy /api -> http://127.0.0.1:5000
├── notebooks/
│   ├── xl_offine.ipynb        # Pipeline trích xuất đặc trưng và tạo chỉ mục FAISS
│   ├── outputs/faiss_store/   # Các tệp chỉ mục FAISS và ánh xạ JSON (đã đính kèm sẵn)
│   └── vncorenlp_model/       # Bộ tách từ VnCoreNLP (đã đính kèm sẵn)
└── dataset/                   # Thư mục đặt dữ liệu tải về (không lưu trên Git)
```

---

## Hướng dẫn cài đặt và sử dụng

### Yêu cầu môi trường

- **Python** 3.10+
- **Java (JDK/JRE)** đã thêm vào biến môi trường `PATH` (bắt buộc cho `py_vncorenlp`)
- **Node.js** 18+ và `npm`
- **MongoDB** đang chạy cục bộ hoặc MongoDB Atlas

### Bước 1: Tải mã nguồn và dữ liệu

1. Clone repository về máy:
   ```bash
   git clone https://github.com/Trinh2212/CT208E_TOURISM_MTVN.git
   cd CT208E_TOURISM_MTVN
   ```
2. Tải bộ dữ liệu (`raw_dataset.json` và thư mục `images/`) từ [Google Drive](https://drive.google.com/drive/folders/1s6m4e9cKXQjwDh8YenAPv6TFZCambBM6?usp=sharing) và đặt vào đường dẫn:
   ```text
   dataset/raw/
   ├── raw_dataset.json
   └── images/
   ```
   *(Các tệp chỉ mục FAISS trong `notebooks/outputs/faiss_store/` và bộ tách từ VnCoreNLP trong `notebooks/vncorenlp_model/` đã có sẵn trong repository, nên bạn không cần tải thêm và không cần chạy lại `notebooks/xl_offine.ipynb` nếu sử dụng bộ dữ liệu mặc định. Chỉ cần chạy lại notebook này khi bạn tự cập nhật hoặc thay đổi bộ dữ liệu để sinh lại chỉ mục FAISS.)*

### Bước 2: Cấu hình biến môi trường

Sao chép file mẫu `backend/.env.example` thành `backend/.env` và điền giá trị phù hợp:

```env
MONGODB_URI=<your-mongodb-uri>
MONGODB_DATABASE=<database-name>
MONGODB_TIMEOUT_MS=5000

DATASET_PATH=<path-to-raw-dataset-json>
DATA_ROOT=<path-to-dataset-root-dir>

FAISS_STORE_DIR=<path-to-faiss-store-dir>
VNCORENLP_DIR=<path-to-vncorenlp-dir>
```

Các đường dẫn tương đối trong `backend/.env` sẽ tự động được tính từ thư mục gốc dự án.

### Bước 3: Cài đặt Backend

Từ thư mục gốc dự án:

```bash
python -m venv backend/.venv
```

Kích hoạt môi trường ảo:

- **Windows (PowerShell):** `.\backend\.venv\Scripts\Activate.ps1`
- **Linux / macOS:** `source backend/.venv/bin/activate`

Cài đặt thư viện Python:

```bash
pip install -r backend/requirements.txt
```

### Bước 4: Khởi tạo MongoDB và nạp dữ liệu

Chạy lần lượt các script từ thư mục gốc dự án:

```bash
# 1. Tạo 3 collections kèm JSON Schema và indexes
python -m backend.scripts.init_db

# 2. (Tùy chọn) Kiểm tra toàn bộ dataset và ảnh trước khi ghi DB
python -m backend.scripts.import_dataset --dry-run

# 3. Nạp dữ liệu vào MongoDB (hỗ trợ upsert an toàn khi chạy lại)
python -m backend.scripts.import_dataset

# 4. Kiểm tra toàn vẹn dữ liệu và tham chiếu chéo trong MongoDB
python -m backend.scripts.validate_data
```

### Bước 5: Chạy ứng dụng

Mở 2 cửa sổ terminal song song:

```bash
# Terminal 1 - Khởi chạy Backend Flask tại http://127.0.0.1:5000
python -m flask --app backend.app run
```

```bash
# Terminal 2 - Khởi chạy Frontend React tại http://127.0.0.1:5173
cd frontend
npm install
npm run dev
```

Mở trình duyệt tại `http://127.0.0.1:5173` để sử dụng ứng dụng. Vite đã cấu hình sẵn proxy chuyển toàn bộ yêu cầu `/api/*` sang backend ở cổng `5000`.

---

## API Reference

| Method | Endpoint | Tham số | Mô tả |
| :---: | :--- | :--- | :--- |
| `GET` | `/api/health` | - | Kiểm tra trạng thái backend và kết nối MongoDB |
| `GET` | `/api/provinces` | `scheme` (`former` \| `current`) | Lấy danh mục tỉnh/thành theo địa giới trước hoặc sau sáp nhập |
| `GET` | `/api/tourism-types` | - | Lấy danh mục 8 loại hình du lịch |
| `GET` | `/api/places` | `province_id`, `tourism_type_id` | Lấy danh sách địa điểm, hỗ trợ lọc kết hợp |
| `GET` | `/api/places/<place_id>` | - | Lấy chi tiết địa điểm (địa chỉ 2 giai đoạn, tọa độ, mô tả, thư viện ảnh) |
| `GET` | `/api/images/<image_id>` | - | Trả về tệp ảnh gốc của địa điểm |
| `POST` | `/api/search` | `multipart/form-data`: `query_text`, `query_image`, `province_id`, `tourism_type_id` | Tìm kiếm theo 4 chế độ tự động, trả về Top-3 địa điểm kèm bằng chứng khớp |

---

## Lưu ý khi vận hành

- **Lần đầu khởi động backend:** Hệ thống tự động tải trọng số tiền huấn luyện của `vinai/phobert-base` và `google/vit-base-patch16-224` từ Hugging Face về bộ nhớ đệm cục bộ, nên quá trình nạp ban đầu sẽ mất thêm thời gian tùy tốc độ mạng.
- **Lỗi `VnCoreNLP`:** Đảm bảo máy đã cài Java (`java -version` chạy được trên terminal) và `VNCORENLP_DIR` trỏ đúng thư mục chứa `VnCoreNLP-1.2.jar`.
- **Lỗi `503 database_unavailable`:** Kiểm tra dịch vụ MongoDB đang chạy và chuỗi kết nối `MONGODB_URI` trong `backend/.env`.
