# OS-05 · VFX: hiệu ứng hình ảnh

## Mục tiêu

hf-os làm được phần lớn việc VFX của một video ngắn ngay trong project HTML: nền và chất liệu sinh bằng shader,
hậu kỳ (glow, grain, quang sai, light leak, CRT), hạt (pháo hoa, tuyết, tia lửa), và VFX trên footage thật
(tách nền, mask, theo dõi chuyển động, chiều sâu). Mọi thứ chạy local, dùng thư viện mã nguồn mở, và **seekable**:
tua tới frame nào cũng ra đúng một hình, nên render song song và render lại luôn khớp.

**Không làm:** thay After Effects hay Nuke cho VFX điện ảnh; mô phỏng chất lỏng hay khói thời gian thực trong trình duyệt
(phần đó render sẵn bằng Blender, xem P4).

## Hiện trạng (upstream v0.10.1)

- **VFX chain trong core**: `packages/core/src/vfx.ts` + `packages/core/src/runtime/vfx.ts`.
  - Gắn vào phần tử bằng thuộc tính `data-vfx-chain` (JSON có version).
  - Mỗi def có tham số có kiểu (number, enum, bool, ref) và kernel GLSL ES 3.00 với uniform `u_size`, `u_t`, `u_fps`,
    `u_src`, `u_<key>`, xuất ra `out vec4 fragColor`.
  - Ba kiểu capture: `none` (shader tự sinh hình), `self` (đọc pixel của chính phần tử), `backdrop` (đọc mọi thứ bên dưới,
    như adjustment layer).
  - Tham số `animatable` chạy được theo biến CSS `--vfx-<nodeId>-<key>`.
  - Hiện có **5 def**, port từ hiệu ứng After Effects: `fractal-noise`, `displacement-map`, `luma-matte`, `noise`, `wave-warp`.
    Danh sách là một mảng hằng `HF_VFX`, **chưa có chỗ đăng ký thêm def**.
  - Capture `self` và `backdrop` dùng html-in-canvas của Chrome. Lúc render thì chạy được, nhưng muốn xem trước trong Studio
    phải bật `chrome://flags/#canvas-draw-element`.
- **`packages/shader-transitions`**: 14 chuyển cảnh WebGL (`domain-warp`, `whip-pan`, `glitch`, `light-leak`,
  `chromatic-split`, `gravitational-lens`...).
- **Registry** có vài component kiểu VFX: `grain-field`, `grain-overlay`, `particle-image-reveal`, `particle-text-dissolve`,
  `chromatic-aberration-wipe`, `rgb-glitch-text`, `caption-particle-burst`.
- **Adapter** `three` và `typegpu` (WebGPU); Studio có Motion Blur panel và chỉnh màu (color grading); media-use có tách nền.
- **Studio chưa có giao diện VFX chain**: không file nào trong `packages/studio/src` dùng `HF_VFX` hay `data-vfx-chain`.

## Nguồn shader chính: glsl-studies

[gokayfem/glsl-studies](https://github.com/gokayfem/glsl-studies), đã đọc README, LICENSE, `credit.md`,
`THIRD_PARTY_NOTICES.md` và một shader mẫu:

- **License MIT** (© 2026 Gökay Aydoğan), áp cho mã GLSL, tài liệu và ảnh preview. Phân phối lại shader thì kèm license
  của dự án và các ghi chú bên thứ ba liên quan (hash của David Hoskins, công thức của Inigo Quilez, ACES fit...,
  đa số MIT, có cái CC0 hoặc public domain).
- **454 shader**, chia theo chủ đề: chất liệu (Materials, Metals, Ceramics, Textiles, Skin, Wear...), thiên nhiên
  (Terrain, Liquids, Ice, Plants, Leaves, Fur, Minerals), khí quyển (Volumes 40 cái), đồ vật (Mechanical, Electronics,
  Urban, Construction), **Game VFX** (4 bộ × 10: palette, stylized, realistic, animated). Có ảnh preview cho từng shader.
- Định dạng: `#version 300 es`, `uniform vec2 uResolution; uniform float uTime;`, `out vec4 fragColor;`, có sẵn `main()`,
  vẽ trên một tam giác phủ kín khung hình, **không nhận texture**: toàn bộ là hình sinh bằng thuật toán.
  Có thêm uniform riêng từng shader (`uOpen`, `uLightPreset`, `uWindStrength`, `uCamPos`...).
  Sculpt và Materials là module hàm, phải ghép với `00_common.glsl`.
- **Khớp gần như hoàn toàn với VFX chain**: cùng GLSL ES 3.00, cùng `fragColor`, chỉ phụ thuộc thời gian. Port bằng cách
  đổi tên `uResolution → u_size`, `uTime → u_t`, các uniform riêng → `u_<key>`, và đăng ký thành def `capture: "none"`.
- Lưu ý: Terrain Series III dùng ảnh Wikimedia Commons làm tham chiếu, phải kiểm license từng ảnh. Shader
  raymarching (Volumes, Terrain) có thể nặng khi render bằng CPU.

## Thiết kế

### P0 · VFX pack và nhập glsl-studies

- **Điểm mở rộng (code của fork ở `packages/core/src/os/vfx/`)**: `registerVfxDef(def)` thêm def vào một registry phụ;
  `getVfxDef(id)` trong `vfx.ts` tìm trong `HF_VFX` trước, rồi tới registry phụ. Đây là sửa file upstream duy nhất
  (1–2 dòng, ghi vào `PATCHES.md`).
- **Def nằm trong project, không nằm trong runtime**: 454 shader mà nhét vào `runtime-inline` thì runtime phình to.
  Mỗi project chỉ chứa những def nó dùng:

  ```
  <project>/vfx/<pack>/<id>.glsl   # kernel đã port
  <project>/vfx/<pack>/<id>.json   # def: id, label, capture, params, nguồn, license
  <project>/vfx/<pack>/LICENSE     # MIT + THIRD_PARTY_NOTICES của pack
  ```

  Lúc compile, `htmlCompiler` nhúng các def được `data-vfx-chain` tham chiếu, và gọi `registerVfxDef` trước khi runtime vẽ.

- **Bộ chuyển đổi** `scripts/os/vfx-import-glsl-studies.mjs`: đọc bản clone của glsl-studies, đổi tên uniform, ghép module
  `00_common.glsl` cho Sculpt/Materials, sinh tham số từ uniform riêng (mặc định lấy theo README của từng bộ, cái nào không
  rõ thì đánh dấu `needs-review`), chép preview, chép license. Ra thư mục `os/vfx-packs/glsl-studies/`.
- **Kiểm tra tự động cho cả 454 shader** (`hf-os vfx check --pack glsl-studies`):
  compile trong Chrome headless; render frame t=0, 1, 2 s hai lần, pixel phải trùng (deterministic); đo ms/frame ở
  1080p, có và không có `--browser-gpu`. Shader quá ngưỡng thì gắn nhãn `heavy` và có tham số `quality`
  (render độ phân giải thấp hơn rồi phóng lên).
- **CLI** (luật trong `packages/cli/AGENTS.md`):

  | Lệnh                                         | Làm gì                                                                        |
  | -------------------------------------------- | ----------------------------------------------------------------------------- |
  | `vfx list [--pack] [--category] [--json]`    | Danh sách def: core, pack đã cài, nhãn `heavy`                                |
  | `vfx show <id>`                              | Tham số, preview, license, số đo hiệu năng                                    |
  | `vfx add <id> --to <selector> [--param k=v]` | Chép def vào `vfx/` của project và thêm node vào `data-vfx-chain` của phần tử |
  | `vfx check [<id>\|--pack]`                   | Compile, deterministic, hiệu năng, đủ license                                 |
  | `vfx import glsl-studies <path>`             | Chạy bộ chuyển đổi trên một bản clone                                         |

- **Nghiệm thu:** ít nhất 90 % shader của glsl-studies qua `vfx check`; `vfx add volumes/<id> --to "#bg"` làm nền
  của một composition, render ra MP4, render lần hai khớp từng pixel.

### P1 · Thư viện hậu kỳ (đọc pixel: `self` / `backdrop`)

Viết mới dưới dạng def của fork, mỗi cái một kernel ngắn, có tham số animatable:

| Nhóm             | Hiệu ứng                                                                                   |
| ---------------- | ------------------------------------------------------------------------------------------ |
| Ánh sáng         | glow/bloom, halation, light leak, lens flare đơn giản, god rays 2D                         |
| Ống kính         | chromatic aberration, vignette, lens distortion, tilt-shift, rack focus blur               |
| Phim và màn hình | film grain theo luma, gate weave, CRT (scanline, mask, cong màn), VHS, halftone, dithering |
| Biến dạng        | heat haze, ripple, kaleidoscope, mirror, pixel sort, glitch khối, datamosh giả             |
| Ghép lớp         | chroma key (phông xanh) có khử viền màu, mask hình học có feather, blend mode mở rộng      |

- Tận dụng `luma-matte`, `displacement-map` và kiểu `backdrop` có sẵn (adjustment layer).
- Chuyển cảnh: thêm vào `shader-transitions` những cái còn thiếu, lấy từ [gl-transitions](https://github.com/gl-transitions/gl-transitions)
  (mỗi file ghi license riêng, đa số MIT; kiểm từng file).

### P2 · Hạt và mô phỏng

- **Hệ hạt deterministic**: mỗi hạt có seed; vị trí tính theo công thức của `t` (đạn đạo, gió, xoáy), hoặc mô phỏng với
  bước thời gian cố định rồi cache theo keyframe. Không bao giờ phụ thuộc thứ tự seek.
- Emitter gắn vào phần tử: chữ, logo, viền, path SVG.
- Số lượng lớn (>50k hạt) chạy WebGPU qua adapter `typegpu` có sẵn; nhỏ hơn dùng WebGL2 instancing.
- Preset: pháo hoa (khớp bộ mẫu Tết, OS-22), tuyết, bụi, tàn lửa, tia lửa, confetti, lấp lánh, mưa, lá rơi.

### P3 · VFX trên footage (AI chạy local)

Mỗi công cụ ra một **chuỗi mask hoặc map dạng video**, nạp vào def qua tham số `ref` (đã có `HfVfxRefParam`):

| Việc                                                    | Công cụ mã nguồn mở               | License (kiểm lại khi đưa vào)                                     |
| ------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------ |
| Tách người, rotoscope theo object                       | SAM 2 (Meta)                      | Apache-2.0                                                         |
| Bản đồ chiều sâu: sương theo độ sâu, DOF, parallax 2.5D | Depth Anything V2 **Small**       | Small: Apache-2.0; Base/Large: CC BY-NC 4.0, không dùng thương mại |
| Tách nền người nhanh                                    | MediaPipe Selfie Segmentation     | Apache-2.0                                                         |
| Điểm mốc mặt, tay (gắn hiệu ứng vào mặt)                | MediaPipe Face/Hand Landmarker    | Apache-2.0                                                         |
| Theo dõi điểm, mặt phẳng (gắn chữ vào footage)          | OpenCV (optical flow, homography) | Apache-2.0                                                         |
| Tách nền ảnh                                            | rembg                             | MIT (model đi kèm có license riêng)                                |

Tránh: Robust Video Matting (GPL-3.0), CoTracker và các model có điều khoản phi thương mại, trừ khi chỉ dùng nội bộ.

### P4 · Element VFX render sẵn bằng Blender

- Khói, lửa, nổ, chất lỏng: mô phỏng trong Blender, render ra PNG sequence hoặc ProRes 4444 có alpha, đặt vào timeline
  với blend mode. Máy đã có Blender MCP, nên agent dựng mô phỏng theo yêu cầu được.
- Thư viện element của fork (`os/vfx-elements/`) do fork tự render, license rõ ràng.

### Studio (đi cùng P1)

- Bảng **Effects**: lưới preview, tìm theo tên/nhóm, kéo thả lên layer; bảng tham số có keyframe (qua biến CSS animatable);
  bật/tắt từng node, đổi thứ tự trong chain.
- Thiếu cờ html-in-canvas thì báo rõ và vẫn xem trước được các def `capture: "none"`.

### Skill `/hf-os-vfx`

Khi người dùng xin hiệu ứng ("nền khói tím chuyển động", "chữ bốc cháy", "pháo hoa cuối video"): tìm def phù hợp
(`vfx list --json`), thêm bằng `vfx add`, chỉnh tham số, chụp `snapshot` để kiểm, nhắc hiệu năng nếu def `heavy`.

## Thư viện và nguồn khác đáng dùng

| Nguồn                            | License                             | Dùng cho                                                           |
| -------------------------------- | ----------------------------------- | ------------------------------------------------------------------ |
| glsl-studies                     | MIT                                 | Nền, chất liệu, khí quyển, Game VFX (P0)                           |
| gl-transitions                   | Theo từng file, đa số MIT           | Chuyển cảnh (P1)                                                   |
| pmndrs/postprocessing            | MIT                                 | Hậu kỳ cho cảnh three.js: bloom, DOF, SSAO, god rays               |
| webgl-noise (Ashima / stegu)     | MIT                                 | Hàm nhiễu simplex, cellular cho kernel tự viết                     |
| three.js (shader trong examples) | MIT                                 | Tham khảo kernel hậu kỳ                                            |
| Shadertoy                        | **Mặc định CC BY-NC-SA 3.0**        | Chỉ học kỹ thuật; không chép code trừ khi tác giả ghi license khác |
| LYGIA                            | Prosperity / Patron, không phải OSS | Chỉ dùng khi có license thương mại                                 |

## Rủi ro

- `vfx.ts` đang được upstream phát triển tích cực (exporter từ After Effects), nên có thể conflict. Giữ phần sửa ở `getVfxDef`
  càng nhỏ càng tốt, và đề xuất điểm mở rộng này lên upstream.
- Shader raymarching nặng khi máy render không có GPU; phải đo trước và cảnh báo trong `vfx show`.
- Def `self` / `backdrop` phụ thuộc cờ html-in-canvas của Chrome. Cờ đổi theo phiên bản Chrome thì kéo theo producer.
- 454 shader là "studies", chất lượng và mức hoàn thiện không đều: tuyển một bộ "đã duyệt" (khoảng 60–80 cái) để hiển thị
  mặc định, phần còn lại để trong mục "thử nghiệm".
