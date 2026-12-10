# Triển Lãm Văn Hóa Tương Tác: Đờn Ca Tài Tử Nam Bộ

Xây dựng trang web triển lãm văn hóa tương tác phục vụ bài thuyết trình trực tiếp về **Đờn Ca Tài Tử Nam Bộ**, kết hợp hành trình khám phá theo từng chương (kèm trình mô phỏng âm thanh ngũ cung của các nhạc cụ truyền thống) và chuyển tiếp mượt mà sang **Minigame 10 câu hỏi trắc nghiệm** có giải thích đáp án chi tiết.

---

### Xác Nhận Định Hướng & Quyết Định Cốt Lõi

> [!IMPORTANT]
> Kế hoạch này tổng hợp trực tiếp từ yêu cầu ban đầu và 3 lựa chọn bạn đã xác nhận:

- **Phong cách thị giác đã chọn**: Di sản ấm áp như giấy dó và gỗ mun (nền giấy thủ công ngà ấm, chữ mực than, điểm nhấn gỗ mun và đồng thau cổ).
- **Trải nghiệm thuyết trình & âm thanh đã chọn**: Điều hướng theo từng chương trình chiếu rõ ràng, tích hợp mô phỏng âm thanh nhạc cụ (Web Audio API) giúp người nghe cảm nhận trực tiếp âm sắc và thang âm ngũ cung ngay khi đang thuyết trình.
- **Hình thức Minigame đã chọn**: 10 câu hỏi trắc nghiệm 4 lựa chọn (A/B/C/D) xoay quanh kiến thức Đờn Ca Tài Tử vừa giới thiệu, hiển thị đáp án đúng/sai tức thì kèm giải thích văn hóa ngắn gọn sau mỗi câu.

---

### 1. Tổng Quan & Giá Trị Cốt Lõi

- **Mục tiêu trải nghiệm**: Biến bài thuyết trình truyền thống thành một không gian triển lãm số trang trọng, mạch lạc. Người trình bày có thể dẫn dắt khán giả đi qua từng chương nội dung lớn, bấm gảy/kéo thử âm thanh từng loại nhạc cụ để minh họa sinh động, sau đó nhấn chuyển tiếp sang phần trò chơi tương tác 10 câu để ôn tập và khuấy động không khí lớp học/buổi thuyết trình.
- **Đối tượng sử dụng**: Người thuyết trình đứng lớp/hội trường (điều khiển nhanh theo chương hoặc chế độ toàn màn hình từng chương) và khán giả tham gia tương tác trả lời 10 câu hỏi cuối buổi.
- **Cấu trúc nội dung triển lãm (5 Chương + Minigame)**:
  1. **Chương 01 — Khởi Nguồn & Di Sản UNESCO**: Lịch sử hình thành cuối thế kỷ XIX từ nhạc lễ, nhã nhạc cung đình Huế hòa quyện dân ca Nam Bộ; dấu mốc UNESCO ghi danh ngày 05/12/2013.
  2. **Chương 02 — Không Gian & Tinh Thần "Tài Tử"**: Giải mã chữ "Tài tử" (người tri âm, chơi nhạc bằng tâm hồn chứ không thuần túy vì mưu sinh), sinh hoạt đờn ca miệt vườn sông nước.
  3. **Chương 03 — Phòng Trưng Bày Nhạc Cụ & Thanh Âm Ngũ Cung**: Trình bày bộ Tứ tuyệt / Ngũ tuyệt (Đàn kìm, Đàn tranh, Đàn cò, Đàn bầu, Ghi-ta phím lõm, Song lang) theo bố cục hồ sơ hiện vật bảo tàng, đi kèm phím bấm nghe mô phỏng thang âm *Hò – Xự – Xang – Xê – Cống*.
  4. **Chương 04 — Hệ Thống 20 Bài Bản Tổ & Dạ Cổ Hoài Lang**: Khám phá cấu trúc 4 hơi điệu kinh điển (*6 Bắc, 3 Nam, 4 Oán, 7 Hạ/Lễ*) và bước chuyển sang bản *Dạ cổ hoài lang* (Cao Văn Lầu) khai sinh vọng cổ.
  5. **Chương 05 — Chuyển Tiếp Sang Minigame (10 Câu Hỏi)**: Cầu nối trang trọng dẫn vào phần trắc nghiệm kiểm tra kiến thức với 10 câu hỏi dễ nhớ, bám sát toàn bộ 4 chương trước.

---

### 2. Trải Nghiệm Người Dùng & Ngôn Ngữ Thiết Kế

- **Bảng màu Di sản Giấy Dó & Gỗ Mun (60-30-10)**:
  - *60% Nền giấy dó ấm (`--background`)*: `#F6F1E7` (trắng ngà ấm, tạo cảm giác trang giấy cổ dịu mắt khi chiếu màn hình lớn).
  - *30% Bề mặt cấu trúc (`--surface` & `--ink`)*: Nền thẻ `#EFE8DA`, đường kẻ mảnh `#D8CEBC`, chữ chính màu mực tàu/gỗ mun `#1F1812`, chữ phụ `#62564A`.
  - *10% Điểm nhấn di sản (`--accent`)*: Đồng thau cháy `#8C5226` và son trầm `#9A3412` chỉ dùng cho nút hành động chính, mục đang chọn và phản hồi đáp án.
- **Hệ thống chữ viết (Typography hỗ trợ đầy đủ dấu tiếng Việt)**:
  - *Tiêu đề trưng bày*: `Cormorant Garamond` / `Playfair Display` (chữ có chân thanh lịch, tạo chiều sâu lịch sử).
  - *Văn bản đọc & thuyết trình*: `Plus Jakarta Sans` hoặc `Source Serif 4` với độ rộng cột tối ưu (65–75 ký tự/dòng) và khoảng cách dòng thoáng (`1.7`–`1.8`) giúp khán giả ngồi xa vẫn dễ đọc.
  - *Số chỉ mục & thống kê*: Dùng chữ số thẳng hàng (`tabular-nums`) cho số thứ tự chương, năm mốc và bảng điểm.
- **Bố cục & Kỷ luật thị giác**:
  - *Thanh điều hướng 3 vùng gọn gàng*: Tên triển lãm ở bên trái — 4 liên kết chương giữa (1–2 từ, nằm trên 1 dòng) — 1 nút chuyển nhanh sang Minigame ở bên phải.
  - *Thanh tiến độ & Điều hướng chương khi thuyết trình*: Thanh chỉ mục chương nổi gọn nhẹ (`01 / Khởi nguồn`, `02 / Tinh thần`, `03 / Nhạc cụ`, `04 / 20 Bản tổ`, `05 / Minigame`) kèm nút `Chương trước` / `Chương tiếp theo` (hỗ trợ cả phím mũi tên trái/phải trên bàn phím).
  - *Không lạm dụng thẻ viền/nhãn con nhộng*: Siêu dữ liệu (năm 2013, nhóm hơi điệu, xuất xứ) hiển thị bằng chữ tinh gọn ngăn cách bởi dấu `·` thay vì đóng khung viên thuốc rườm rà; hạn chế thẻ lồng trong thẻ, dùng đường kẻ mảnh `1px` và khoảng trắng rộng.
- **Minh họa & Hình ảnh chuyên biệt**:
  - Tạo sẵn bộ 5–6 tranh minh họa nghệ thuật đồng bộ phong cách sơn mài / ký họa màu nước trên giấy dó cho: Ảnh bìa không gian Đờn ca tài tử sân vườn Nam Bộ, Đàn kìm, Đàn tranh, Đàn bầu, Ghi-ta phím lõm và Dạ cổ hoài lang; kèm khung dự phòng vẽ SVG họa tiết truyền thống để đảm bảo không bao giờ vỡ hình.
- **Phản hồi chuyển động (Motion)**:
  - Chuyển cảnh mượt dưới 200ms theo đường cong dịu mắt; hiệu ứng rung dây đàn nhẹ khi bấm thử âm thanh nhạc cụ; hiệu ứng chuyển câu hỏi rõ ràng và bảng tổng kết điểm cuối bài.

---

### 3. Quyết Định Sản Phẩm & Đánh Đổi Kỹ Thuật

- **Quyết định 1 — Tái tạo âm thanh bằng Web Audio API thay vì file MP3 ngoài**:
  - *Lựa chọn*: Tổng hợp trực tiếp âm sắc dây gảy (Đàn kìm, Đàn tranh, Ghi-ta phím lõm), dây kéo/nhấn (Đàn cò, Đàn bầu), tiếng gõ nhịp (Song lang) và 5 nốt thang âm ngũ cung (*Hò – Xự – Xang – Xê – Cống*) ngay trên trình duyệt bằng bộ dao động âm thanh và bộ lọc vật lý (Karplus-Strong / FM synthesis nhẹ).
  - *Lý do*: Hoạt động tức thì 100% không độ trễ mạng, không bao giờ lỗi link âm thanh khi thuyết trình trên lớp hay hội trường.
  - *Phương án đã cân nhắc*: Nhúng file âm thanh từ nguồn ngoài (rủi ro hỏng đường dẫn hoặc chậm tải).

- **Quyết định 2 — Trải nghiệm kép: Cuộn tự do hoặc Chuyển từng Chương thuyết trình**:
  - *Lựa chọn*: Kết hợp trang triển lãm cuộn mạch lạc với thanh điều hướng từng chương (kèm phím tắt mũi tên $\leftarrow$ / $\rightarrow$ để chuyển chương/slide mượt mà) và nút chuyển tiếp dứt khoát sang màn hình Minigame tập trung.
  - *Lý do*: Vừa giữ được vẻ đẹp đọc dài của một triển lãm văn hóa, vừa giúp người thuyết trình trình chiếu mạch lạc như slide mà không bị phân tán khi bước vào phần trò chơi.
  - *Phương án đã cân nhắc*: Chia tách thành 2 trang web riêng biệt hoặc chỉ làm slide cứng nhắc.

- **Quyết định 3 — Lưu trạng thái cục bộ trên trình duyệt**:
  - *Lựa chọn*: Toàn bộ dữ liệu 5 chương triển lãm, bộ nhạc cụ, 20 bài bản tổ và ngân hàng 10 câu hỏi được tổ chức chặt chẽ ở phía client; lưu kết quả làm bài gần nhất vào `localStorage`.
  - *Lý do*: Không yêu cầu đăng nhập hay máy chủ phức tạp, sẵn sàng trình chiếu ngay lập tức với độ ổn định tuyệt đối.

---

### 4. Kiến Trúc Hệ Thống & Luồng Tương Tác

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ĐỜN CA TÀI TỬ NAM BỘ — EXHIBITION APP                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────┐    ┌───────────────────────────────────────────┐  │
│  │  Top Navigation  │    │        Presentation Control Rail          │  │
│  │  (3-Zone Header) │    │  [01..05] + Phím mũi tên + Nút Minigame   │  │
│  └────────┬─────────┘    └─────────────────────┬─────────────────────┘  │
│           │                                    │                        │
│           ▼                                    ▼                        │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                       CHẾ ĐỘ TRIỂN LÃM (Exhibition View)          │  │
│  │  ├─ Ch.01: Khởi nguồn & UNESCO 2013 (Bố cục cột đọc + chú thích)  │  │
│  │  ├─ Ch.02: Tinh thần Tài tử & Không gian sông nước                │  │
│  │  ├─ Ch.03: Phòng Nhạc Cụ ◄──► [Web Audio Pentatonic Synthesizer]  │  │
│  │  ├─ Ch.04: 20 Bài Bản Tổ (Lọc 4 hơi điệu) & Dạ Cổ Hoài Lang       │  │
│  │  └─ Ch.05: Cổng Chuyển Tiếp Sang Minigame (Tóm tắt & Bắt đầu)     │  │
│  └─────────────────────────────────┬─────────────────────────────────┘  │
│                                    │ Nhấn "Bắt đầu Minigame 10 câu"     │
│                                    ▼                                    │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │                       CHẾ ĐỘ MINIGAME (Quiz Mode)                 │  │
│  │  ├─ Thanh tiến trình (Câu 1/10 .. 10/10) + Điểm hiện tại          │  │
│  │  ├─ Thẻ câu hỏi + 4 đáp án A/B/C/D (khóa chọn sau khi xác nhận)   │  │
│  │  ├─ Khung giải thích kiến thức tức thì sau khi chọn đáp án        │  │
│  │  └─ Màn hình Tổng kết: Điểm số, Xếp hạng tài tử, Xem lại & Chơi lại│ │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

- **Dữ liệu & Trạng thái chính**:
  - `viewMode` (`exhibition` | `minigame`): Điều khiển chuyển đổi mượt giữa không gian triển lãm thuyết trình và sân chơi trắc nghiệm tập trung (có nút quay lại bài thuyết trình bất kỳ lúc nào).
  - `activeChapter`: Theo dõi chương đang trình chiếu (01–05), đồng bộ với vị trí cuộn trang và nút tiến/lùi chương.
  - `selectedInstrument` & `selectedScaleGroup`: Chọn nhạc cụ đang xem chi tiết trong phòng trưng bày và lọc nhóm 20 bài bản tổ (Bắc, Nam, Oán, Hạ/Lễ).
  - `quizState`: Lưu chỉ số câu hỏi hiện tại (0–9), đáp án đã chọn, trạng thái đã chấm điểm, tổng điểm đúng và danh sách câu đã trả lời để xem lại ở bước tổng kết.
- **Phản hồi tương tác & Xử lý lỗi**:
  - Khi người dùng bấm nút nghe thử nhạc cụ hoặc nốt ngũ cung, khởi tạo/mở khóa `AudioContext` an toàn (theo chuẩn tương tác người dùng của trình duyệt) và hiển thị hiệu ứng sóng/dây đàn đang rung.
  - Trong Minigame, mỗi câu hỏi khóa lựa chọn sau khi người dùng chọn đáp án, hiển thị rõ biểu tượng Đúng/Sai (kèm văn bản chứ không chỉ dùng màu sắc) và ô giải thích trước khi hiện nút `Câu tiếp theo`.
