# LAB 21 · Báo cáo (1 trang)

Nguyễn Văn Đăng · MSSV `2A202603371` · Lớp L3A · Bài cá nhân. Xem [TEAM.md](../TEAM.md).

Đường LogiX · Base `Qwen/Qwen3-0.6B` · Adapter `live` huấn luyện trên Google Colab Tesla T4 (FP16). [Notebook tái lập](../notebooks/Lab21_colab.ipynb) · [Phiên thực nghiệm Colab](https://colab.research.google.com/drive/1JY6jKGDSa5xEw8BnRvJqA4YAPFvNpxJt)

Công cụ AI đã dùng: OpenAI Codex hỗ trợ rà soát code, thiết lập thí nghiệm và đối chiếu kết quả.

Artifact công khai trên Hugging Face. [Adapter PEFT](https://huggingface.co/nguyenvandang/lab21-logix-qwen3-0.6b/tree/2623f9bab867d1e0e75ba8c6c1fffbbb8588a1ab) · [GGUF Q4_K_M](https://huggingface.co/nguyenvandang/lab21-logix-qwen3-0.6b/blob/2623f9bab867d1e0e75ba8c6c1fffbbb8588a1ab/n21-Q4_K_M.gguf) · [GGUF Q8_0](https://huggingface.co/nguyenvandang/lab21-logix-qwen3-0.6b/blob/2623f9bab867d1e0e75ba8c6c1fffbbb8588a1ab/n21-Q8_0.gguf)

## 1 · Mask audit
Trong mẫu `A-0002`, mode `decision` tính loss trên 37/1.194 token, gồm lệnh `assign_vehicle` và token kết thúc. Tool results làm ngữ cảnh cho quyết định vì chúng do SQLite trả về. Xem [mask audit](mask_audit.md) và [kết quả gốc](../results/mask_audit.json).

## 2 · Train
Kiểm tra dữ liệu trước train có 1.040 dòng tool-call từ 360 task train, với 0 `task_id` trùng dev. Tỷ lệ token mang loss là 3,08%. [Số liệu chuẩn bị dữ liệu](../results/data_audit.json)

Cấu hình LoRA `r=16`, `α=32`, `all-linear`, learning rate `2e-4`, batch hiệu dụng 8, 1 epoch, seed 21. Lượt train hoàn tất 130 bước trong 694,7 giây, cập nhật 10.092.544 tham số. Loss train ghi ở bước 5 và 130 lần lượt là 0,6454 và 0,0039. Chất lượng gọi tool được đo riêng trên tập dev bằng trạng thái SQLite sau từng lượt. [Metadata huấn luyện](../results/train_meta.json)

## 3 · Base vs adapted trên cùng 60 task dev mỗi contract (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| Base tool-call | few-shot | 0.25 (15/60) | 14.207 |
| Adapted tool-call | zero-shot | 0.97 (58/60) | 3.439 |
| Hồi quy text-to-SQL | few-shot cả hai | 0.17 → 0.18 (10 → 11/60) | — |

Trên 60 task tool-call, adapted vượt baseline few-shot từ 15 lên 58 task đạt cả ba lượt, với ít token hơn trên mỗi lượt đạt. Tỷ lệ câu trả lời SQL đúng định dạng tăng từ 67,22% lên 91,11%. Theo checker thực thi SQL, số task đạt cả ba lượt tăng một task. [So sánh gốc](../results/compare.json) · [Từng lượt chạy](../results/summary.md)

## 4 · Export trên cùng 30 task tool-call (k = 3)

| File | MB | pass^3 |
|---|---|---|
| Adapted HF | — | 0.9667 (29/30) |
| `n21-f16.gguf` | 1.198,2 | 1.0000 (30/30) |
| `n21-Q8_0.gguf` | 639,4 | 1.0000 (30/30) |
| `n21-Q4_K_M.gguf` | 396,7 | 1.0000 (30/30) |

GGUF chứa chat template. Cả ba bản chạy với `llama-server --jinja` và gửi `enable_thinking=false`. Trên lát dev này, Q4_K_M đạt cùng số task ổn định như f16 với khoảng một phần ba dung lượng. [Kết quả round-trip](../results/export.json)

## 5 · Điều chúng tôi chưa chắc
Tập dev dùng các tình huống tổng hợp của cùng thế giới LogiX. Với một cấu hình lấy mẫu và ít lượt thử trên mỗi task, điểm có thể thay đổi nếu đổi seed hoặc môi trường chạy. So sánh HF với GGUF bao gồm cả thay đổi backend và chat template. So sánh các file GGUF với bản f16 trên cùng backend giúp quan sát ảnh hưởng của lượng tử hóa rõ hơn.
