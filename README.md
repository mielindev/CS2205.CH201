# Nghiên cứu Phương pháp Căn chỉnh Đa tiêu chí dựa trên DPO để Nâng cao Chất lượng Tạo sinh Bài hát

> **Research on DPO-based Multi-Preference Alignment to Enhance Song Generation Quality in Large Language Models**

## 📌 Thông tin Sinh viên / Author Info

- **Họ và tên:** Phạm Việt Quang
- **MSSV (Student ID):** 250104021
- **Lớp (Class):** CS2205.CH201
- **Môn học:** Phương pháp nghiên cứu khoa học trong Tin học.

---

## 🔗 Liên kết / Links

- **📄 Slide thuyết trình (PDF):** [Link_to_PDF_on_Github](https://github.com/mielindev/CS2205.CH201/blob/fbb60b40fd4581db22e763190e7d57e96b95e41d/Quang%20Ph%E1%BA%A1m%20Vi%E1%BB%87t%20-%20CS2205.SEP2025.DeCuong.FinalReport.Template.Slide.pdf)
- **📺 Video báo cáo (YouTube):** [Link_YouTube_Video](https://youtu.be/mlLXPDtLr-0)

---

## 📝 Tóm tắt / Abstract

Nghiên cứu này giải quyết thách thức trong việc tạo sinh bài hát từ lời (lyrics-to-song) bằng Mô hình Ngôn ngữ Lớn (LLMs). Mặc dù Audio LLMs đã phát triển mạnh, việc tạo ra sự hòa hợp giữa giọng hát (vocal) và nhạc đệm (accompaniment) vẫn là một bài toán khó do cấu trúc phức tạp và thiếu dữ liệu chất lượng cao.

Đề tài đề xuất một khung phương pháp mới kết hợp kiến trúc **LeLM (Parallel Modeling)** và kỹ thuật **DPO (Direct Preference Optimization)**. Phương pháp này cho phép tinh chỉnh mô hình theo đa tiêu chí (khớp lời, tuân thủ chỉ dẫn, tính nhạc) thông qua quy trình xây dựng dữ liệu bán tự động, giúp nâng cao chất lượng âm thanh và tính thẩm mỹ của bài hát.

---

## 🚀 Giải pháp Đề xuất / Proposed Methods

### 1. Kiến trúc LeLM (Parallel Modeling)

Thay vì dự đoán token xen kẽ truyền thống, nghiên cứu sử dụng mô hình Transformer (~2 tỷ tham số) với chiến lược mô hình hóa song song:

- **Mixed Tokens:** Do Language Model dự đoán, nắm bắt cấu trúc tổng thể (giai điệu, nhịp điệu).
- **Dual-track Tokens:** Do Autoregressive Decoder dự đoán song song, tách biệt giọng hát và nhạc đệm.
- **Delay Pattern:** Kỹ thuật tham chiếu thông tin tương lai ($t+k$) để đồng bộ hóa tốt hơn.

### 2. Music Codec 48kHz

Sử dụng bộ Codec tần số cao để chuyển đổi giữa âm thanh và token rời rạc:

- **Encoder:** MuEncoder + RVQ.
- **Decoder:** Diffusion Transformer + VAE (loại bỏ bước Mel-spectrogram trung gian).

### 3. Quy trình DPO Bán tự động (Semi-automated DPO)

Xây dựng cặp dữ liệu so sánh (Win-Lose) dựa trên 3 tiêu chí lọc:

- **Lyrics Alignment:** Dựa trên lỗi âm vị (Phoneme Errors > 40) sử dụng ASR.
- **Prompt Consistency:** Điểm tương đồng văn bản/âm thanh (MuQ-MuLan score).
- **Musicality:** Sử dụng Reward Model đánh giá tính nghệ thuật (>80%).

---

## 📅 Lộ trình Huấn luyện / Training Pipeline

Quy trình gồm 3 giai đoạn tiến bộ:

1.  **Pre-training:** Huấn luyện LeLM học mối liên kết đa phương thức (Lyrics - Mixed Tokens).
2.  **Modular Extension:** Đóng băng LeLM, huấn luyện AR Decoder để tái tạo chi tiết âm thanh (Dual-track).
3.  **Multi-preference Alignment:** Tinh chỉnh toàn bộ hệ thống bằng DPO với nội suy tuyến tính.

---

## 📊 Kết quả Mong đợi / Expected Results

Dựa trên phân tích thực nghiệm, nghiên cứu kỳ vọng đạt được các chỉ số vượt trội so với baseline (SongGen, YuE):

- **Phoneme Error Rate (PER):** Giảm xuống **~7.2%**.
- **Fréchet Audio Distance (FAD):** Đạt mức **~2.68**.
- **Prompt Adherence (MuQ-A):** Đạt **~0.83**.
- **Mean Opinion Score (MOS):** Cải thiện sự hòa hợp Vocal-Instrument và chất lượng tổng thể tiệm cận hệ thống thương mại (Suno V4.5).

---

## 📚 Tài liệu Tham khảo / References

- [1] Lin et al. (2025). DUO-TOK: Dual-Track Semantic Music Tokenizer. arXiv:2511.20224.
- [2] Zeng et al. (2024). Token-level direct preference optimization. arXiv:2404.11999.
- [3] Yuan et al. (2025). YuE: Scaling Open Foundation Models for Long-Form Music Generation. arXiv:2503.08638.
- _(Xem đầy đủ trong file báo cáo)_

---

_This repository is part of the coursework for CS2205 at VNU-HCM University of Information Technology._
