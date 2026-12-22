# BÀI TẬP
Thực hiện các yêu cầu sau với dữ liệu 'vn_housing_dataset.csv':
1. Lấy ra thông tin từ các cột diện tích, chiều dài, chiều rộng, giá nhà.
2. Kiểm tra các thông tin bất thường, loại bỏ nếu thấy bất hợp lý.
3. Chuẩn hóa thông tin (ví dụ: giá nhà với đơn vị "tỷ" thì đổi hết sang đơn vị "triệu", nếu có).
4. Lấy thêm thông tin từ cột ngày, format lại thành "Ngày_Tháng_Năm"
5. Lưu lại dữ liệu đã làm sạch, chuẩn hóa, loại bỏ bất thường… vào file csv khác

# CÁCH CHẠY
Các tệp CSV được lưu bằng [Git LFS](https://git-lfs.com), nên cần cài Git LFS trước. Nếu notebook báo `KeyError` với tên cột, CSV đang là tệp con trỏ: chạy `git lfs pull`.

```bash
git lfs install
git clone https://github.com/Tynab/NumPy.git
cd NumPy
pip install -r requirements.txt
jupyter notebook DA08_BaiTap12345_An.ipynb
```

# KẾT QUẢ
| Tệp | Nội dung |
| --- | --- |
| `vn_housing_dataset.csv` | Dữ liệu gốc: 82.496 tin đăng, từ 05/08/2019 đến 05/08/2020. |
| `data_valid.csv` | 14.541 dòng đạt mọi điều kiện. Số đo và giá là số, đơn vị nằm trong tên cột. |
| `data_invalid.csv` | 67.955 dòng bị loại, giữ nguyên giá trị gốc và có thêm cột `Lý do`. |

Một dòng hợp lệ phải:
- không trùng hoàn toàn với tin trước đó;
- có đủ dài, rộng, diện tích và giá, với đơn vị nhận biết được;
- có dài × rộng lệch không quá 10% so với diện tích;
- có giá từ 5 đến 1.000 triệu/m².

Các ngưỡng này nằm ở mục Fields của notebook.
