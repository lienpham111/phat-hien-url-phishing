# Phát hiện URL lừa đảo (phishing)

![Python 3.13](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![scikit-learn 1.6.1](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost 3.4.1](https://img.shields.io/badge/XGBoost-3.4.1-1A6FB5)
![Kaggle](https://img.shields.io/badge/Kaggle-Tesla%20T4-20BEFF?logo=kaggle&logoColor=white)
![XeLaTeX](https://img.shields.io/badge/B%C3%A1o%20c%C3%A1o-XeLaTeX-008080?logo=latex&logoColor=white)

Dự án xây dựng và đánh giá các mô hình học máy nhận diện URL phishing **chỉ từ chuỗi URL**, không truy cập hay tải nội dung trang web. Các mô hình được kiểm thử trên những tên miền chưa xuất hiện khi huấn luyện.

| Thông tin | Nội dung |
| --- | --- |
| Học phần | Học máy, Khoa Công nghệ Thông tin, Trường Đại học Công nghệ Thông tin và Truyền thông (ICTU) |
| Giảng viên hướng dẫn | TS. Nguyễn Tuấn Anh |
| Nhóm thực hiện | Nhóm 03 |
| Báo cáo | [Bản PDF](latex_page/Bao%20cao%20mon%20Hoc%20may.pdf) · [Mã nguồn LaTeX](latex_page) |
| Thực nghiệm | [Notebook PhiUSIIL](notebooks/01_phiusiil_phishing.ipynb) · [Notebook Mendeley](notebooks/02_mendeley_phishing.ipynb) |

## Mục lục

1. [Giới thiệu](#1-giới-thiệu)
2. [Thành viên và nhiệm vụ](#2-thành-viên-và-nhiệm-vụ)
3. [Dữ liệu](#3-dữ-liệu)
4. [Quy trình thực hiện](#4-quy-trình-thực-hiện)
5. [Mô hình](#5-mô-hình)
6. [Kết quả](#6-kết-quả)
7. [Cấu trúc thư mục](#7-cấu-trúc-thư-mục)
8. [Hướng dẫn chạy lại](#8-hướng-dẫn-chạy-lại)
9. [Biên dịch báo cáo](#9-biên-dịch-báo-cáo)
10. [Tài liệu tham khảo](#10-tài-liệu-tham-khảo)

## 1. Giới thiệu

Danh sách đen có tốc độ tra cứu cao nhưng không nhận diện được các địa chỉ mới đăng ký. Dự án sử dụng học máy để dự đoán cho những URL chưa từng xuất hiện, với ba nguyên tắc:

- **Cảnh báo sớm:** đầu vào chỉ là chuỗi URL nên có thể kiểm tra trước khi mở trang web.
- **Chống rò rỉ dữ liệu:** dữ liệu được chia theo tên miền đăng ký, mỗi tên miền chỉ thuộc một tập.
- **Đánh giá thận trọng:** mô hình được so sánh trên ba mức thông tin đầu vào; kết quả chính tính trên bộ đặc trưng chỉ dùng tên máy chủ.

## 2. Thành viên và nhiệm vụ

| STT | Họ và tên | Nhiệm vụ phụ trách |
| --- | --- | --- |
| 1 | Nguyễn Văn Minh | Lập kế hoạch và thiết kế quy trình thực hiện đề tài<br>Xây dựng bộ đặc điểm nhận dạng URL, chia dữ liệu<br>Xây dựng mô hình kết hợp từ các mô hình của nhóm<br>Đánh giá khả năng nhận diện các trang web mới |
| 2 | Phạm Thị Bích Liên | Nghiên cứu các hình thức lừa đảo trực tuyến<br>Thu thập, làm sạch và thống kê dữ liệu<br>Huấn luyện và so sánh ba mô hình học máy<br>Phân tích đặc điểm quan trọng của URL lừa đảo |
| 3 | Nguyễn Văn Chỉnh | Xử lý chuỗi ký tự của URL làm dữ liệu đầu vào<br>Huấn luyện các mô hình học máy còn lại<br>Kiểm tra độ ổn định và phân tích các lỗi dự đoán<br>Xây dựng và chạy thử chương trình kiểm tra URL |

## 3. Dữ liệu

| Bộ dữ liệu | Số URL | Hợp pháp | Phishing | Nguồn |
| --- | ---: | ---: | ---: | --- |
| PhiUSIIL Phishing URL | 235.795 | 134.850 (57,19%) | 100.945 (42,81%) | [UCI, mã 967](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset) |
| Mendeley Phishing URL | 450.176 | 345.738 (76,80%) | 104.438 (23,20%) | [Mendeley Data](https://doi.org/10.17632/vfszbj9b36.1) |

Sau khi làm sạch, dữ liệu được chia theo tỉ lệ xấp xỉ 70/15/15:

| Bộ dữ liệu | Huấn luyện | Kiểm định | Kiểm tra |
| --- | ---: | ---: | ---: |
| PhiUSIIL | 165.320 | 34.891 | 35.159 |
| Mendeley | 315.162 | 64.138 | 70.309 |

Kho không chứa dữ liệu gốc. Hai bộ dữ liệu được công bố theo giấy phép CC BY 4.0 và tải trực tiếp từ nguồn ở trên.

## 4. Quy trình thực hiện

Hai notebook áp dụng cùng một quy trình chín bước:

![Quy trình thực nghiệm chín bước](images/quy_trinh.png)

Siêu tham số, ngưỡng quyết định và mô hình cuối cùng được xác định ở bước 5 đến bước 7. Tập kiểm tra chỉ được sử dụng từ bước 8.

## 5. Mô hình

| Mô hình | Dữ liệu đầu vào | Vai trò |
| --- | --- | --- |
| Logistic Regression | Đặc trưng từ vựng | Mô hình chính |
| Random Forest | Đặc trưng từ vựng | Mô hình chính |
| XGBoost | Đặc trưng từ vựng | Mô hình chính |
| Complement Naive Bayes | Tần suất cặp ký tự (bigram) | Mô hình chính |
| Linear SVM | TF-IDF của n-gram ký tự | Mô hình đối chiếu |
| Stacking | Xác suất của RF, XGBoost, Linear SVM, Complement NB | Mô hình đối chiếu |
| Majority, Decision Stump | Lớp đa số; một đặc trưng từ vựng | Mô hình cơ sở |

Đặc trưng từ vựng là các đại lượng tính từ chuỗi URL như độ dài, số dấu chấm, số chữ số và entropy. N-gram ký tự là các chuỗi con liên tiếp của URL.

## 6. Kết quả

Kết quả trên tập kiểm tra, chỉ sử dụng tên máy chủ, ngưỡng quyết định 0,5. Dòng in đậm là mô hình cuối cùng của từng bộ dữ liệu, được chọn bằng kiểm định chéo 5 phần trước khi sử dụng tập kiểm tra.

**PhiUSIIL**

| Mô hình | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0,8141 | 0,6415 | 0,7176 | 0,7947 |
| Random Forest | 0,8560 | 0,6439 | 0,7349 | 0,8372 |
| XGBoost | 0,8640 | 0,6501 | 0,7420 | 0,8444 |
| Complement Naive Bayes | 0,8323 | 0,5692 | 0,6761 | 0,8173 |
| Linear SVM | 0,8908 | 0,7308 | 0,8029 | 0,9075 |
| **Stacking** | **0,8741** | **0,7785** | **0,8235** | **0,9111** |
| Majority | 0,0000 | 0,0000 | 0,0000 | 0,5000 |
| Decision Stump | 0,7375 | 0,5740 | 0,6456 | 0,7124 |

**Mendeley**

| Mô hình | Precision | Recall | F1 | ROC-AUC |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0,4649 | 0,5440 | 0,5014 | 0,7455 |
| Random Forest | 0,4313 | 0,5764 | 0,4934 | 0,7561 |
| XGBoost | 0,4651 | 0,5701 | 0,5123 | 0,7679 |
| Complement Naive Bayes | 0,4187 | 0,6994 | 0,5239 | 0,7607 |
| **Linear SVM** | **0,7401** | **0,5447** | **0,6275** | **0,8742** |
| Stacking | 0,5236 | 0,8159 | 0,6379 | 0,8907 |
| Majority | 0,0000 | 0,0000 | 0,0000 | 0,5000 |
| Decision Stump | 0,6753 | 0,2337 | 0,3472 | 0,6003 |

Đường cong ROC của sáu mô hình học máy trên tập kiểm tra:

| PhiUSIIL | Mendeley |
| --- | --- |
| ![Đường cong ROC trên PhiUSIIL](latex_page/images/roc_phi.png) | ![Đường cong ROC trên Mendeley](latex_page/images/roc_men.png) |

**Nhận xét**

- Linear SVM trên n-gram ký tự có F1 cao hơn ba mô hình dùng đặc trưng từ vựng ở cả hai bộ dữ liệu.
- Khi sử dụng toàn bộ URL, F1 của mô hình cuối cùng đạt 0,9977 và 0,9954. Kết quả này chịu ảnh hưởng lớn của khác biệt hình thức giữa hai lớp, chẳng hạn giao thức *https*, nên không được dùng làm căn cứ đánh giá chính.
- Mô hình phù hợp làm lớp cảnh báo sớm, chưa phù hợp để tự động chặn truy cập.

## 7. Cấu trúc thư mục

```text
phat-hien-url-phishing/
├── notebooks/
│   ├── 01_phiusiil_phishing.ipynb    # thực nghiệm trên bộ PhiUSIIL, có kết quả chạy
│   └── 02_mendeley_phishing.ipynb    # thực nghiệm trên bộ Mendeley, có kết quả chạy
├── latex_page/
│   ├── Bao cao mon Hoc may.tex       # mã nguồn LaTeX của báo cáo
│   ├── Bao cao mon Hoc may.pdf       # bản PDF của báo cáo
│   └── images/                       # logo và các hình trong báo cáo
├── images/                           # hình dùng trong README
├── .gitignore                        # tệp không đưa lên kho
├── requirements.txt                  # thư viện cần cài đặt
└── README.md
```

## 8. Hướng dẫn chạy lại

### 8.1. Chạy thực nghiệm trên Kaggle

1. Vào Kaggle, chọn *Create > New Notebook*, sau đó *File > Import Notebook* và tải lên một tệp trong thư mục `notebooks/`.
2. Chọn *Add Input* và thêm bộ dữ liệu tương ứng:
   - Notebook 01 cần tệp `PhiUSIIL_Phishing_URL_Dataset.csv`.
   - Notebook 02 cần tệp `URL dataset.csv`.
3. Trong *Settings*, bật *Internet* và chọn *Accelerator* là GPU T4.
4. Chọn *Run All*. Lần chạy trong báo cáo mất khoảng 53 phút với PhiUSIIL và 1 giờ 42 phút với Mendeley.

Hạt giống ngẫu nhiên được cố định (`SEED = 42`). Để chạy nhanh, đặt `SETS = ["host_only"]` ở Bước 0 của notebook.

### 8.2. Chạy chương trình kiểm tra URL

Bước 9 của mỗi notebook tạo tệp `deployment.zip` trong mục *Output*. Tải về, giải nén rồi chạy:

```bash
pip install -r requirements.txt
python app.py
```

Sau đó mở `http://127.0.0.1:5000` để nhập URL cần kiểm tra. Chương trình cũng có API `POST /predict`.

## 9. Biên dịch báo cáo

Báo cáo dùng **XeLaTeX**.

- **Overleaf:** tải thư mục `latex_page/` lên, chọn *Menu > Compiler > XeLaTeX* rồi biên dịch.
- **Trên máy** (TeX Live hoặc MiKTeX):

  ```bash
  cd latex_page
  latexmk -xelatex "Bao cao mon Hoc may.tex"
  ```

## 10. Tài liệu tham khảo

- A. Prasad, S. Chandra (2024), "PhiUSIIL: A diverse security profile empowered phishing URL detection framework based on similarity index and incremental learning", *Computers & Security*, vol. 136, 103545.
- Jishnu K. S. Kaitholikkal, Arthi B. (2024), "Phishing URL dataset", *Mendeley Data*, phiên bản 1, DOI: [10.17632/vfszbj9b36.1](https://doi.org/10.17632/vfszbj9b36.1).

Danh mục đầy đủ có trong [báo cáo](latex_page/Bao%20cao%20mon%20Hoc%20may.pdf).
