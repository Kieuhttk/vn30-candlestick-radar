# Bằng chứng kiểm thử

Mã nguồn ứng dụng và kiểm thử tham chiếu: `e763cb8121430243a166ac537a8e2d2569af1089`. Dữ liệu nghiên cứu chốt tại ngày 27/11/2026.

| Môi trường | Kết quả đã kiểm chứng | Tệp bằng chứng |
|---|---|---|
| Linux, Python 3.12.14 | 250 passed, 0 failed/error/skip | `pytest_linux_20261201.xml`, `test_manifest_linux_20261201.json` |
| Windows, ngày 01/12/2026 | 250 passed trong 105,11 giây | `pytest_windows_20261201.xml`, sinh trên máy Windows |

Tệp XML do pytest tạo; manifest ghi môi trường, tham số chạy và mã băm XML/mã nguồn. Bằng chứng Linux chỉ xác nhận lần chạy Linux.

`encoding_regression_linux_20261201.json` ghi kiểm tra hồi quy mô phỏng bảng mã cp1252 trên Linux: cách đọc mặc định trước bản sửa gây `UnicodeDecodeError`; cách đọc UTF-8 chỉ định của bản hiện tại đạt. Đây là kiểm tra mô phỏng bảng mã, không phải log chạy trên Windows.

## Chạy trên Windows

Từ thư mục gốc dự án:

```powershell
.\.venv\Scripts\python.exe -m pytest -q --junitxml=report/verification/pytest_windows_20261201.xml
if ($LASTEXITCODE -ne 0) { throw "Tests failed. Inspect pytest output." }
```

Lệnh dùng bảng mã mặc định của máy để kiểm tra bản sửa đọc UTF-8 trong `tests/test_auto_update.py`. XML được tạo trực tiếp trên Windows. Mục 10A của `docs/RESEARCH_GUIDE.md` có lệnh ghi thêm log và manifest Windows.

Các tệp `pytest_final.log`, `pytest_final.xml`, `test_manifest.json` là hồ sơ lịch sử của bộ 239 kiểm thử tại commit `6570a33`; các tệp này không đại diện cho lần kiểm chứng hiện tại. Log lỗi trước bản sửa UTF-8 được giữ trong lịch sử Git của commit `e763cb8`, không dùng làm bằng chứng chạy thành công.

Chạy pytest không cần khóa SSI. Việc sửa bảng mã kiểm thử và dọn tệp vá/sao lưu không thay đổi dữ liệu Demo, mã số học, protocol hoặc bảng nghiên cứu Q1–Q3.
