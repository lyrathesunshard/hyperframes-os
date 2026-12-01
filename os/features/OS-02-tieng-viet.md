# OS-02 · Tiếng Việt: Studio, caption, giọng đọc

## Mục tiêu

Người làm video tiếng Việt dùng hf-os từ đầu đến cuối mà không vướng: giao diện Studio tiếng Việt, caption hiện
đủ dấu và không bị cắt dấu, nhận dạng giọng nói (ASR) tiếng Việt chính xác, có giọng đọc (TTS) tiếng Việt chạy local.

**Không làm (ở giai đoạn này):** dịch thông báo của CLI (agent đọc chúng, giữ tiếng Anh), dịch toàn bộ docs.

## Hiện trạng (upstream v0.10.1)

- Studio: khoảng 290 file `.tsx` trong `packages/studio/src`, **không có thư viện i18n**, chữ viết thẳng trong JSX.
  Đã có linter cho chữ hiển thị: `scripts/check-studio-copy-dashes.mjs`.
- Caption: 17 khối `caption-*` trong `registry/blocks` (karaoke, clip-wipe, glitch, matrix-decode...). Chưa ai kiểm
  với chữ có dấu chồng (ễ, ợ, ặ).
- ASR: `transcribe` dùng whisper local; `whisper/modelForLanguage.ts` đã đổi model `.en` sang model đa ngôn ngữ
  khi có `--language`. Parakeet không có `vi` (`PARAKEET_LANGUAGES` trong `whisper/parakeet.ts`), nên `auto` rơi về whisper.
- TTS: Kokoro, `SUPPORTED_LANGS` trong `packages/cli/src/tts/manager.ts` không có `vi`.

## Thiết kế

### P0 · Khung i18n cho Studio

- **Lấy chính câu tiếng Anh làm key** (kiểu gettext): `t("Export video")`. Thiếu bản dịch thì hiện tiếng Anh.
  Mỗi chỗ sửa trong file upstream chỉ là bọc chuỗi có sẵn, nên diff nhỏ, đọc vẫn hiểu, conflict dễ giải.
- Code của fork ở `packages/studio/src/os/i18n/`:
  - `vi.ts`: `Record<string, string>`, gom theo màn hình bằng comment.
  - `index.ts`: `t(text, vars?)` cho code thường, `useT()` cho component (re-render khi đổi ngôn ngữ),
    nội suy `{name}`, số nhiều đơn giản (tiếng Việt không chia số nhiều, nên phần này rất gọn).
  - Ngôn ngữ lưu ở `localStorage` (bọc try/catch); mặc định lấy theo `navigator.language`.
  - Nút chọn ngôn ngữ trong phần cài đặt của Studio.
- Không dùng i18next ở P0: thêm phụ thuộc và cách viết key khác hẳn code upstream. Cần tới ICU/plural phức tạp thì xét lại.
- `scripts/os/i18n-check.mjs`: quét `t("…")` trong Studio, báo chuỗi chưa có trong `vi.ts` và chuỗi thừa; chạy trong CI của fork.
- Thứ tự dịch: màn Home/danh sách project → thanh trên và hộp thoại Export → Timeline → Inspector/Property panel
  → menu chuột phải → toast và thông báo lỗi.
- **Nghiệm thu:** đổi sang Tiếng Việt thì các màn trên không còn chuỗi tiếng Anh; `i18n-check` xanh; test upstream của Studio không đổi.

### P0 · Caption và font tiếng Việt

- **Kiểm glyph:** thêm một kiểm tra vào browser gate (`hyperframes check`): đoạn text có ký tự tiếng Việt
  (U+00C0–U+01B0, U+1EA0–U+1EF9) mà font khai báo không có glyph (dùng `document.fonts.check(font, text)`, đo
  fallback) thì báo lỗi, chỉ ra phần tử và font.
- **Dấu bị cắt:** rà 17 khối caption với câu thử "Ễnh ương kêu ộp ộp: ặ ẫ ỡ ữ ỵ Ặ Ẫ Ỡ Ữ Ỵ" (chữ hoa có dấu là chữ cao nhất). Chỗ nào dùng
  `overflow: hidden`, `clip-path` hoặc mask theo chiều cao dòng thì nới vùng cắt (`line-height` ≥ 1.25, đệm trên).
- **Bộ font an toàn cho tiếng Việt** (Google Fonts, OFL, có subset `vietnamese`): Be Vietnam Pro, Inter, Montserrat,
  Nunito, Lexend, Roboto, Noto Sans/Serif, Lora, Playfair Display; chữ viết tay: Dancing Script, Pacifico.
  Đưa vào `themes/` một theme `vi.css` dùng các font này, và thêm subset `vietnamese` khi localize font.
- Tiếng Việt viết cách từng âm tiết, nên karaoke theo "từ" thực ra là theo âm tiết. Cách này chấp nhận được;
  ghép từ ghép (word segmentation) để tách dòng đẹp hơn là tuỳ chọn ở P1.

### P1 · ASR tiếng Việt

- `transcribe --language vi`: model mặc định là `medium` (đa ngôn ngữ) thay vì `small`. Viết benchmark trên khoảng 10 clip
  tiếng Việt (giọng Bắc/Trung/Nam), đo WER và độ lệch timing từng từ cho: whisper `small`, `medium`, `large-v3`,
  `large-v3-turbo`, và PhoWhisper của VinAI (cần đổi checkpoint sang ggml; kiểm tra license trước khi dùng).
- Nhận dạng sai dấu là lỗi hay gặp: thêm bước tuỳ chọn sửa chính tả có dấu bằng LLM, chỉ sửa chữ, giữ timing.

### P1 · TTS tiếng Việt local

- Kokoro không có tiếng Việt. Ứng viên (đều phải kiểm license giọng trước khi đưa vào):
  - **Piper** (engine MIT): có giọng `vi_VN`; nhẹ, chạy CPU. Là lựa chọn đầu tiên.
  - **VieNeu-TTS**, các bản fine-tune **F5-TTS** tiếng Việt: chất lượng cao hơn, có clone giọng, nặng hơn;
    nhiều bản là CC-BY-NC (cấm dùng thương mại).
- Thêm engine vào `tts` dưới dạng provider của fork (`packages/cli/src/os/tts/`), chọn bằng `--engine piper`;
  `--voice vi_*` tự chọn Piper.
- **Nghiệm thu:** `hyperframes tts "Xin chào các bạn" --voice <giọng vi>` chạy offline, ra WAV, timing ghép được với caption.

### P2 · Nội dung tiếng Việt

- Mẫu project `init` có bản tiếng Việt (caption, lời thoại mẫu, font vi).
- Lời thoại và tiêu đề tiếng Việt viết theo các skill `vietnamese-*` đã cài (giọng văn, xưng hô, quy định quảng cáo).

## Rủi ro

- Mỗi chuỗi bọc `t()` là một chỗ sửa file upstream. Không cần ghi từng chuỗi vào `PATCHES.md`, chỉ ghi theo màn hình.
  Upstream đổi chữ thì bản dịch cũ thành "chuỗi thừa", `i18n-check` sẽ báo.
- Chất lượng ASR/TTS tiếng Việt khác nhau nhiều giữa các vùng miền: benchmark phải có đủ ba miền.
