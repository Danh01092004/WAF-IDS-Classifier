# 🛡️ AI Phân Loại Cảnh Báo WAF/IDS - Giảm False Positive

## 📋 Giới Thiệu

Dự án này sử dụng **Trí tuệ nhân tạo (AI)** và **Machine Learning** để phân loại và đánh giá các cảnh báo từ hệ thống **Web Application Firewall (WAF)** và **Intrusion Detection System (IDS)**, nhằm **giảm thiểu tỷ lệ False Positive** - một vấn đề phổ biến trong các hệ thống bảo mật.

## 🎯 Mục Đích

- **Giảm False Positive**: Tự động phân loại và lọc các cảnh báo giả, giúp đội ngũ bảo mật tập trung vào các mối đe dọa thực sự
- **Tăng hiệu quả vận hành**: Giảm thời gian và công sức xử lý các cảnh báo không cần thiết
- **Nâng cao độ chính xác**: Sử dụng AI để học từ dữ liệu lịch sử và cải thiện khả năng phát hiện theo thời gian
- **Hỗ trợ ra quyết định**: Cung cấp mức độ tin cậy (confidence score) cho mỗi phân loại

## ⚡ Tính Năng Chính

- [ ] Phân loại cảnh báo WAF/IDS tự động
- [ ] Đánh giá mức độ nghiêm trọng của cảnh báo
- [ ] Phát hiện các pattern tấn công phổ biến (SQL Injection, XSS, DDoS, etc.)
- [ ] Dashboard trực quan hóa kết quả
- [ ] API tích hợp với các hệ thống SIEM hiện có
- [ ] Học liên tục từ feedback của người dùng

## 🛠️ Công Nghệ Sử Dụng

- **Ngôn ngữ**: Python 3.x
- **Machine Learning**: Scikit-learn, TensorFlow/PyTorch
- **Xử lý dữ liệu**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn
- **API**: FastAPI/Flask

## 📁 Cấu Trúc Dự Án

```
WAF-IDS-Classifier/
├── data/                   # Dữ liệu training/testing
├── models/                 # Các model đã train
├── src/                    # Source code chính
│   ├── preprocessing/      # Tiền xử lý dữ liệu
│   ├── training/           # Training models
│   ├── inference/          # Dự đoán/phân loại
│   └── utils/              # Các hàm tiện ích
├── notebooks/              # Jupyter notebooks cho EDA
├── tests/                  # Unit tests
├── api/                    # API endpoints
├── requirements.txt        # Dependencies
└── README.md
```

## 🚀 Hướng Dẫn Cài Đặt

```bash
# Clone repository
git clone https://github.com/Danh01092004/WAF-IDS-Classifier.git
cd WAF-IDS-Classifier

# Tạo virtual environment
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Cài đặt dependencies
pip install -r requirements.txt
```

## 📊 Dataset

*(Sẽ cập nhật thông tin về dataset được sử dụng)*

## 📈 Kết Quả

*(Sẽ cập nhật metrics và kết quả đánh giá model)*

## 🤝 Đóng Góp

Mọi đóng góp đều được chào đón! Vui lòng tạo Issue hoặc Pull Request.

## 📄 License

*(Sẽ cập nhật)*

## 👤 Tác Giả

- **Danh** - [GitHub](https://github.com/Danh01092004)

---

⭐ Nếu dự án hữu ích, hãy cho một star nhé!
