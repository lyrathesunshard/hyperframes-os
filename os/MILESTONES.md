# Milestone: input và output

Mỗi milestone (M0–M5) ghi rõ:

- **Input**: những thứ phải có trước khi bắt đầu, gồm quyết định của chủ repo, công cụ, dữ liệu và output của milestone trước.
  Thiếu input nào có nhãn **[chặn]** thì chưa bắt đầu được.
- **Output**: những thứ bàn giao, có đường dẫn file hoặc lệnh cụ thể để kiểm.
- **Done khi**: các điều kiện nghiệm thu, kiểm được bằng lệnh hoặc bằng mắt.

Chi tiết thiết kế của từng phần nằm trong `features/OS-xx-*.md`; file này chỉ ghi ranh giới giữa các mốc.

## Tổng quan

| Mốc | Nội dung              | Input chính                                                  | Output chính                                                                              | Cần mốc |
| --- | --------------------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------- | ------- |
| M0  | Nền móng              | Quyền admin repo, git identity, bun                          | `main` = upstream + tài liệu `os/`, CI đã dọn, kết quả test gốc                           | —       |
| M1  | Riêng tư & phong cách | Output M0, nguồn Opuscar                                     | Bản build không telemetry, profile offline, lệnh `style` + 3 style, skill `/hf-os-styles` | M0      |
| M2  | Tiếng Việt            | Output M1, người duyệt tiếng Việt, clip giọng 3 miền         | Studio tiếng Việt, kiểm glyph, caption không cắt dấu, ASR vi                              | M1      |
| M3  | Phát hành & VFX nền   | **Tên sản phẩm**, tài khoản npm, bản clone glsl-studies      | Release `-os.1` cài được, style đợt 1 + 2 style Việt, VFX pack + lệnh `vfx`               | M1, M2  |
| M4  | Tự chủ media & render | Máy render có Docker, giọng Piper vi đã kiểm license         | Render server, TTS vi, bảng Style và Effects trong Studio, hậu kỳ, hạt                    | M3      |
| M5  | VFX trên footage      | Môi trường Python + GPU, model weights, Blender, footage mẫu | Mask, chiều sâu, tracking thành input cho VFX; thư viện element Blender                   | M4      |

Input lặp lại ở mọi mốc: mỗi khi upstream ra release thì làm một PR `sync/upstream-<version>` (xem `README.md`), và test của
upstream phải giữ nguyên kết quả so với mốc gốc ở M0.

---

## M0 · Nền móng

**Mục tiêu:** fork có lịch sử sạch, tài liệu định hướng, CI không chạy nhầm việc của HeyGen, và có kết quả test gốc để so sánh về sau.

### Input

| Input                                                              | Nguồn                               | Trạng thái                                 |
| ------------------------------------------------------------------ | ----------------------------------- | ------------------------------------------ |
| Bản clone, remote `origin` + `upstream`                            | `git clone`, đã có                  | Xong                                       |
| `main` bắt kịp upstream v0.10.1                                    | `git merge --ff-only upstream/main` | Xong ở máy, chưa push                      |
| Tài liệu `os/` (README, PATCHES, BACKLOG, MILESTONES, OS-01..05)   | Nhánh `os/foundation`               | Đã stage, chưa commit                      |
| **[chặn]** Git identity (`user.name`, `user.email`)                | Chủ repo                            | Chưa có                                    |
| **[chặn]** bun 1.4.4 trên PATH (hook lefthook gọi `bun` trực tiếp) | Cài bun                             | Chưa có (đang chạy qua `npx -y bun@1.4.4`) |
| Quyền admin repo GitHub để tắt workflow                            | Chủ repo                            | Có (repo của bạn)                          |

### Output

- Commit `docs(os): …` trên `os/foundation`, merge vào `main`, push `main` lên `origin`.
- Trong GitHub Actions, đã tắt các workflow chỉ dành cho HeyGen (danh sách ở OS-03 → CI), còn lại `ci.yml`, `codeql.yml`,
  `regression.yml`, `windows-render.yml`.
- **Kết quả test gốc**: `bun run build` và `bun run test` trên `main` (Windows và CI Linux), ghi các test vốn đã đỏ vào một issue
  "Baseline v0.10.1". Từ đây, "test upstream xanh" nghĩa là "không đỏ thêm so với danh sách này".
- Issue hoặc milestone trên GitHub cho M1–M5, mỗi issue trỏ tới phần `OS-xx Px` tương ứng.

### Done khi

- `git log origin/main` có commit tài liệu; `CLAUDE.md` trỏ tới `os/README.md`.
- Tab Actions chỉ còn các workflow được giữ.
- Có issue Baseline với số test pass/fail của cả hai nền tảng.

---

## M1 · Riêng tư & phong cách

**Mục tiêu:** bản build của hf-os không gửi dữ liệu đi, chạy offline; người dùng làm được phim theo một style có sẵn.

### Input

| Input                                                                  | Nguồn                                                      | Ghi chú                                                            |
| ---------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------ |
| Output M0                                                              | M0                                                         | Kết quả test gốc để so                                             |
| Hiểu biết về các công tắc telemetry                                    | OS-01 → Hiện trạng                                         | tsup `define`, `VITE_HYPERFRAMES_NO_TELEMETRY`, `telemetryEnabled` |
| Quyết định: profile offline là mặc định, `HF_OS_ONLINE=1` để bật cloud | Chủ repo                                                   | Đề xuất: có                                                        |
| Nguồn style: `STYLE.md` của `watercolor`, `blueprint`, `swiss-motion`  | Plugin Opuscar đã cài, hoặc clone `lemomo-ai/lemo-opuscar` | MIT; giữ ghi công LemoLab                                          |
| Font cho 3 style (OFL, có subset tiếng Việt)                           | Google Fonts                                               | Tải `.woff2` vào pack                                              |

### Output

**OS-01 P0, telemetry tắt ở bản build**

- `packages/cli/src/telemetry/posthogKey.ts` đọc `__HF_OS_POSTHOG_KEY__`; `packages/cli/tsup.config.ts` thêm define.
- Script build của Studio đặt `VITE_HYPERFRAMES_NO_TELEMETRY=1`.
- CLI hf-os ghi `telemetryEnabled: false` vào config dùng chung ở lần chạy đầu (để media-use cũng tắt).
- Test của fork: `packages/cli/src/os/telemetry.test.ts`.

**OS-01 P1, profile offline**

- `packages/cli/src/os/profile.ts` (`osProfile()`, `requireOnline()`).
- Gọi `requireOnline()` ở 8 lệnh cloud: `auth`, `cloud`, `billing`, `publish`, `share`, `templates`, `events`, `feedback`.
- `hyperframes add` đọc registry local; tắt kiểm tra bản mới.

**OS-04 P0, style**

- `os/styles/{watercolor,blueprint,swiss-motion}/` đủ cấu trúc pack (`style.json`, `STYLE.md`, `frame.md`, `theme.css`,
  `caption-skin.html`, `demo/`, `poster.jpg`, `CREDITS.md`).
- `packages/cli/src/os/style/`: `style list`, `style show`, `style apply`, `style check`.
- `skills/hf-os-styles/SKILL.md`, cập nhật các bề mặt danh mục skill theo `CLAUDE.md`.

**Chung**

- `.github/workflows/os-ci.yml`: test của fork + `style check`.
- `os/PATCHES.md` có đủ các dòng cho mọi file upstream đã sửa.

### Done khi

- `hyperframes telemetry status` của bản build báo tắt, nguồn `telemetry_disabled_build`; test upstream không đỏ thêm so với baseline.
- Trên máy chặn mạng ra ngoài: `init`, `lint`, `check`, `snapshot`, `render`, `add <block>` chạy được; lệnh cloud exit 1 kèm thông báo.
- Từ thư mục trống, agent nhận "làm phim 20 giây phong cách blueprint về X" và ra MP4 qua được `check`.
- `style check` xanh cho cả 3 pack.

---

## M2 · Tiếng Việt

**Mục tiêu:** người Việt dùng Studio bằng tiếng Việt; caption và nhận dạng giọng nói tiếng Việt chạy đúng.

### Input

| Input                                                                      | Nguồn                          | Ghi chú                                                             |
| -------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------- |
| Output M1                                                                  | M1                             | Style pack để thêm tên `vi`                                         |
| Danh sách màn hình cần dịch, theo thứ tự                                   | OS-02 P0                       | Home → Export → Timeline → Inspector → menu → toast                 |
| **[chặn]** Người duyệt tiếng Việt cho thuật ngữ Studio                     | Chủ repo                       | Một bảng thuật ngữ (timeline, keyframe, composition…: dịch hay giữ) |
| Câu thử dấu: "Ễnh ương kêu ộp ộp: ặ ẫ ỡ ữ ỵ Ặ Ẫ Ỡ Ữ Ỵ"                     | OS-02                          | Dùng cho 17 block caption                                           |
| Khoảng 10 clip giọng nói tiếng Việt (Bắc, Trung, Nam), có transcript chuẩn | Tự thu hoặc dữ liệu có license | Cho benchmark ASR                                                   |

### Output

- `packages/studio/src/os/i18n/` (`index.ts` với `t()`/`useT()`, `vi.ts`), nút chọn ngôn ngữ, các màn trong danh sách đã bọc `t()`.
- `os/i18n-glossary.md`: bảng thuật ngữ đã duyệt.
- `scripts/os/i18n-check.mjs`, chạy trong `os-ci.yml`.
- Kiểm tra glyph tiếng Việt trong `hyperframes check`.
- Các block caption bị cắt dấu đã sửa (danh sách ghi trong `PATCHES.md`); `themes/vi.css`.
- `transcribe --language vi` mặc định dùng model `medium`; `os/reports/asr-vi.md` với WER và độ lệch timing của từng model.
- Tuỳ chọn, từ backlog: OS-25 (định dạng số và ngày vi-VN), OS-42 (xuất `.srt`/`.vtt`).

### Done khi

- Chọn Tiếng Việt thì các màn trong danh sách không còn chuỗi tiếng Anh; `i18n-check` xanh.
- Câu thử dấu hiện đủ trong cả 17 block caption, khi render ra không bị cắt mũ dấu.
- `check` báo lỗi khi một composition dùng font thiếu glyph tiếng Việt.
- Báo cáo ASR có số liệu cho cả 3 miền.

---

## M3 · Phát hành & VFX nền

**Mục tiêu:** người ngoài cài được hf-os từ một bản release; có thêm style và bộ VFX shader đầu tiên.

### Input

| Input                                                              | Nguồn                            | Ghi chú                           |
| ------------------------------------------------------------------ | -------------------------------- | --------------------------------- |
| Output M1, M2                                                      | M1, M2                           |                                   |
| **[chặn]** Tên sản phẩm, scope npm, tên lệnh                       | Chủ repo                         | Xem OS-03 → Việc cần quyết trước  |
| **[chặn nếu lên npm]** Tài khoản npm + secret `NPM_TOKEN`          | Chủ repo                         | Chỉ GitHub Releases thì không cần |
| Bản clone glsl-studies ghim theo commit                            | `gokayfem/glsl-studies`          | MIT, kèm `THIRD_PARTY_NOTICES.md` |
| Nguồn style còn lại của đợt 1: `ukiyoe`, `risograph`, `whiteboard` | Opuscar                          | MIT                               |
| Tham chiếu hình ảnh cho `dong-ho`, `son-mai`                       | Tự sưu tầm (chỉ để học ngữ pháp) | Tự vẽ lại, không chép tranh       |

### Output

**OS-03, phát hành**

- `scripts/os/pack.mjs`, `.github/workflows/os-release.yml` (chạy khi có tag `v*-os.*`), file `NOTICE`.
- Sửa hằng `STANDALONE_CLI` trong `skills/hyperframes/scripts/plugin-cli.mjs` và `DEFAULT_REPO_SLUG` trỏ về fork; các manifest plugin ghim version của fork.
- README có khối giới thiệu fork; `packages/studio/src/os/brand.ts`.
- GitHub Release `v0.10.x-os.1` có tarball.

**OS-04 P1, style**

- Đủ 6 style đợt 1, cộng `dong-ho` và `son-mai`.
- Các lệnh `style new` và `style import opuscar --seeds`.
- Adapter PixiJS.

**OS-05 P0, VFX**

- `packages/core/src/os/vfx/` (`registerVfxDef`), patch `getVfxDef`, compiler nhúng các def mà project dùng.
- `scripts/os/vfx-import-glsl-studies.mjs` → `os/vfx-packs/glsl-studies/`, kèm bộ "đã duyệt" 60–80 shader.
- Lệnh `vfx list/show/add/check/import`.
- `os/reports/vfx-glsl-studies.md`: kết quả compile, kiểm deterministic, ms/frame của từng shader.

### Done khi

- Trên máy sạch: cài tarball, chạy `hf-os init demo && cd demo && hf-os render` ra MP4; agent chạy skill gọi đúng CLI của fork.
- `style check` xanh cho 8 pack.
- ≥ 90 % shader glsl-studies qua `vfx check`; `vfx add <id> --to "#bg"` render hai lần khớp từng pixel.

---

## M4 · Tự chủ media & render

**Mục tiêu:** team render trên máy của mình, có giọng đọc tiếng Việt local, và chỉnh style lẫn hiệu ứng ngay trong Studio.

### Input

| Input                                                              | Nguồn                       | Ghi chú                           |
| ------------------------------------------------------------------ | --------------------------- | --------------------------------- |
| Output M3                                                          | M3                          | Pipeline release, cơ chế VFX pack |
| **[chặn]** Một máy render (LAN hoặc VPS) có Docker; có GPU thì tốt | Chủ repo                    | Đo được mức tăng tốc khi có GPU   |
| Giọng Piper `vi_VN` đã kiểm license                                | Kho giọng Piper             | Ghi license vào `CREDITS`         |
| Danh sách khoảng 20 hiệu ứng hậu kỳ                                | OS-05 P1                    | Glow, grain, CRT, chroma key…     |
| Thiết kế UI cho bảng Style và Effects                              | Mockup (skill `impeccable`) | Duyệt trước khi code              |

### Output

- `hf-os render-server` (hàng đợi, webhook), `render --remote <url>`, image Docker trên GHCR.
- `tts --engine piper` với giọng `vi`; chuẩn hoá chữ cho TTS tiếng Việt (OS-24) nếu kịp.
- Bảng Phong cách trong Studio; nhạc nền theo style bằng Tone.js.
- Khoảng 20 def hậu kỳ (OS-05 P1), thêm chuyển cảnh từ gl-transitions, bảng Effects trong Studio.
- Hệ hạt deterministic và các preset: pháo hoa, tuyết, tàn lửa, confetti (OS-05 P2).

### Done khi

- Hai người trong team cùng gửi job lên render server và nhận MP4 qua webhook.
- `hf-os tts "Xin chào các bạn" --voice <vi>` chạy offline.
- Kéo một hiệu ứng lên layer trong Studio, đặt keyframe, render ra đúng như preview.
- Hạt pháo hoa ở frame bất kỳ giống nhau, bất kể tua theo thứ tự nào.

---

## M5 · VFX trên footage

**Mục tiêu:** dùng AI chạy local để tạo mask, bản đồ chiều sâu và tracking cho footage thật; ghép thêm element render sẵn từ Blender.

### Input

| Input                                                        | Nguồn                   | Ghi chú                              |
| ------------------------------------------------------------ | ----------------------- | ------------------------------------ |
| Output M4                                                    | M4                      | Def hậu kỳ, tham số `ref`            |
| **[chặn]** Môi trường Python + GPU (CUDA) cho model          | Máy render M4           | CPU chạy được nhưng chậm             |
| Model weights: SAM 2, Depth Anything V2 **Small**, MediaPipe | Tải về, ghi license     | Không dùng bản Base/Large (CC BY-NC) |
| Bộ footage mẫu: người nói, cảnh phố, sản phẩm xoay           | Tự quay hoặc có license | Dùng để kiểm                         |
| Blender + Blender MCP                                        | Đã có trên máy          | Cho element VFX                      |

### Output

- Các lệnh `hf-os vfx mask|depth|track <video>`, ghi chuỗi mask hoặc depth dạng video vào project.
- Các def đọc những chuỗi đó qua `ref`: sương theo chiều sâu, DOF, parallax 2.5D, chữ gắn theo tracking, hiệu ứng theo mặt.
- `os/vfx-elements/`: khoảng 10 element Blender (khói, lửa, nổ, bụi) dạng PNG sequence hoặc ProRes 4444 có alpha, kèm license.
- Skill `/hf-os-vfx` có thêm phần footage.

### Done khi

- Từ một clip người nói: tách nền, thay phông, thêm chữ nằm sau người (theo chiều sâu), render ra MP4 không cần mạng.
- Chữ gắn theo tracking bám mặt phẳng trong suốt clip mẫu, lệch không quá vài pixel.
- Element Blender ghép được bằng blend mode và qua `check`.
