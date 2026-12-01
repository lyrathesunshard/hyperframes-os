# OS-04 · Style Library: thư viện phong cách phim

## Mục tiêu

Người dùng nói "làm phim 40 giây về quán cà phê nhà tôi, phong cách **màu nước**" và agent làm ra một project
HyperFrames đúng chất phong cách đó: chất liệu, màu, chữ, chuyển động, máy quay, âm thanh. Style là mã nguồn mở,
chạy local, ai cũng sửa được và tạo style của riêng mình. Đây là phần thay cho `/style-sampling`
(5 style template trả phí của HyperFrames Pro, kéo từ server HeyGen).

## Nguồn cảm hứng: Lemo-Opuscar

[lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) (đã cài ở máy dưới dạng plugin `lemo-opuscar@lemolab`):

- 51 style, mỗi style có `style.json` (slug, tên EN/CN, nhóm, công dụng), `STYLE.md` (lời nhắc phong cách 9 mục cố định:
  bản chất, chất liệu, logic màu, chữ, chuyển động, ngữ pháp máy quay, âm thanh, "native moves", lỗi hay gặp),
  `DEMO.md` (kịch bản phim mẫu) và một phim demo viết bằng canvas/WebGL.
- Thêm 98 style dạng lời nhắc trong OPUSCAR 98 (`styles.json` công khai trên trang gallery).
- **License:** code và docs MIT, nên `STYLE.md` port được, giữ ghi công LemoLab và bản MIT. Phim demo và ảnh still là
  CC BY 4.0 (dùng được, kể cả thương mại, phải ghi công và ghi rõ đã sửa). Asset bên thứ ba trong demo giữ license riêng
  (file `CREDITS` của từng demo).
- Khác biệt kỹ thuật: demo Opuscar render bằng engine riêng (`core/render`, `engine.js` của từng demo). Port sang
  hf-os nghĩa là viết lại demo thành composition HyperFrames (seekable, chạy qua adapter GSAP/canvas/three), không chép engine.

## Hiện trạng trong repo

- `/hyperframes` đọc file thiết kế ở gốc project: file đầu tiên tồn tại trong `frame.md`, `design.md`, `DESIGN.md`
  (`skills/hyperframes/references/look.md`). Frontmatter (`colors`, `typography`, `spacing`, `components`) là bắt buộc,
  phần chữ là ý đồ.
- 13 "frame preset" ở `skills/hyperframes/assets/frame-presets/` (mỗi cái có `FRAME.md`, `caption-skin.html`,
  `frame-showcase.html`), nhưng đó là look cho slide deck, không phải phong cách phim.
- `themes/` có 3 theme CSS theo hợp đồng 18 token (`themes/CONTRACT.md`).
- `registry/` có khoảng 450 block/component (`hyperframes add`), adapter runtime ở `packages/core/src/runtime/adapters`:
  gsap, waapi, css, animejs, lottie, three, d3, typegpu, các adapter bản đồ.

**Điểm tích hợp chính:** `style apply` chỉ cần ghi ra `frame.md`, và `/hyperframes` tự đọc. Không phải sửa skill upstream.

## Thiết kế

### Một style pack

```
os/styles/<slug>/
  style.json        # manifest (bên dưới)
  STYLE.md          # ngữ pháp phong cách, 9 mục theo khuôn Opuscar
  frame.md          # frontmatter token (màu, chữ, khoảng cách) + tóm tắt ý đồ; thứ được chép vào project
  theme.css         # 18 token theo themes/CONTRACT.md
  caption-skin.html # caption trong thế giới của style (tham khảo, giống frame preset)
  demo/             # composition HyperFrames 10–20 s, qua được lint + check
  poster.jpg        # khung hình đại diện, chụp bằng snapshot
  CREDITS.md        # nguồn gốc, license, ai port
```

`style.json`:

```json
{
  "slug": "watercolor",
  "name": { "en": "Watercolor Brush", "vi": "Màu nước" },
  "category": "hand-drawn",
  "dimension": "2d",
  "uses": ["Phim tài liệu thiên nhiên", "Du lịch", "Giải thích khoa học"],
  "runtimes": ["gsap", "canvas"],
  "fonts": ["Lora", "Be Vietnam Pro"],
  "registry": ["grain-field", "caption-texture"],
  "vi_safe": true,
  "tier": "pack",
  "source": { "from": "lemo-opuscar", "slug": "watercolor", "license": "MIT" }
}
```

Hai mức:

- **`pack`**: đầy đủ như trên; `style check` xanh; có demo render được.
- **`seed`**: chỉ có `style.json` + `STYLE.md`. Dùng để nhập nhanh 98 lời nhắc OPUSCAR 98 và các style cộng đồng
  đóng góp; agent tự dựng look từ lời nhắc.

### CLI (code của fork ở `packages/cli/src/os/style/`, đăng ký 1 dòng trong `commandLoaders`)

| Lệnh                                           | Làm gì                                                                                                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `style list [--json] [--category] [--vi-safe]` | Danh sách style, nhóm, mức                                                                                                                                          |
| `style show <slug>`                            | In `STYLE.md`, đường dẫn poster, block gợi ý                                                                                                                        |
| `style apply <slug>`                           | Trong project: ghi `frame.md`, chép `theme.css` và font vào `assets/`, ghi `.hyperframes/style.json`; `frame.md` đã có thì hỏi, hoặc cần `--yes` khi không có người |
| `style new <slug> [--from <slug>]`             | Tạo style của mình từ khuôn hoặc từ một style có sẵn, kèm phim thử 15–30 s                                                                                          |
| `style check [<slug>]`                         | Kiểm manifest, đủ 9 mục `STYLE.md`, đủ 18 token, font có glyph tiếng Việt khi `vi_safe`, demo qua `lint` + `check`                                                  |
| `style import opuscar [--seeds]`               | Nhập style từ bản Opuscar đã cài/clone, chuyển thành `seed`, giữ ghi công                                                                                           |

Theo đúng luật CLI trong `packages/cli/AGENTS.md`: stdout là dữ liệu, có `--json`, không hỏi khi không có người.

### Skill `/hf-os-styles` (`skills/hf-os-styles/SKILL.md`)

- Người dùng nêu tên style (tiếng Việt hoặc Anh) → `style apply` → đọc `STYLE.md` → làm phim theo `/hyperframes`.
- Chưa chọn style → gợi ý 3 style hợp chủ đề (đọc `uses`), chờ người chọn.
- Muốn "style của riêng mình" → `style new`, quay phim thử, sửa `STYLE.md` theo phản hồi.
- Ghi vào danh mục skill theo mục "Skill catalog maintenance" trong `CLAUDE.md` (nhóm on-demand).

### Studio (P2)

Bảng "Phong cách" trong Studio: lưới poster, xem `STYLE.md`, nút Áp dụng (gọi `style apply` qua studio-server).

### Danh sách style

**Đợt 1, port từ Opuscar (mức `pack`):** `watercolor`, `ukiyoe`, `blueprint`, `swiss-motion`, `risograph`,
`whiteboard`. Đủ các nhóm vẽ tay, in ấn, kỹ thuật và đồ hoạ chuyển động, và đều làm được bằng 2D + GSAP/canvas.

**Đợt 2, style gốc Việt (tự thiết kế, mức `pack`):**

| Slug        | Phong cách    | Ý chính                                                                                             |
| ----------- | ------------- | --------------------------------------------------------------------------------------------------- |
| `dong-ho`   | Tranh Đông Hồ | Khắc gỗ in giấy dó, màu tự nhiên (son, chàm, vàng hoè, đen than), nét viền đen dày, bố cục đối xứng |
| `son-mai`   | Sơn mài       | Nền đen/đỏ son, vàng bạc dát, hiệu ứng "mài lộ" từng lớp, ánh bóng chuyển theo máy quay             |
| `tranh-lua` | Tranh lụa     | Màu loãng trên nền lụa, viền mờ, tông dịu, chuyển cảnh như thấm màu                                 |
| `roi-nuoc`  | Múa rối nước  | 2.5D/3D: mặt nước phản chiếu, thuỷ đình, con rối gỗ sơn, chuyển động lắc của rối                    |
| `co-dong`   | Tranh cổ động | Mảng phẳng, đỏ vàng, chữ khối lớn, bố cục chéo, nét in lụa                                          |
| `gom-lam`   | Gốm men lam   | Hoạ tiết lam trên men trắng (Chu Đậu, Bát Tràng), nét bút lông, chuyển động theo vòng xoay bàn xoay |

**Đợt 3:** nhập 98 seed từ OPUSCAR 98, nâng dần các seed được dùng nhiều lên `pack`.

### Thư viện nên tích hợp (kèm adapter hoặc hướng dẫn)

Mọi thứ phải theo render contract của `/hyperframes`: tua tới frame bất kỳ ra đúng một hình (seekable, deterministic),
nên mọi ngẫu nhiên dùng seed và mọi animation chạy theo thời gian timeline, không theo đồng hồ thật.

| Thư viện                                                                                                    | License                              | Dùng cho style                                       | Việc cần làm                                                            |
| ----------------------------------------------------------------------------------------------------------- | ------------------------------------ | ---------------------------------------------------- | ----------------------------------------------------------------------- |
| [rough.js](https://github.com/rough-stuff/rough)                                                            | MIT                                  | Vẽ tay, phác thảo, whiteboard, ký hoạ                | Cố định `seed` cho từng nét; vẽ lại theo thời gian seek                 |
| [PixiJS](https://github.com/pixijs/pixijs) + [pixi-filters](https://github.com/pixijs/filters)              | MIT                                  | CRT, phim cũ, halftone, pixelate, glitch, ASCII      | **Adapter mới** (tắt ticker, render theo seek), giống adapter `three`   |
| [three.js](https://github.com/mrdoob/three.js) + [postprocessing](https://github.com/pmndrs/postprocessing) | MIT                                  | 3D, low-poly, white-model, tilt-shift, bloom         | Adapter `three` có sẵn; thêm công thức hậu kỳ                           |
| [paper.js](https://github.com/paperjs/paper.js)                                                             | MIT                                  | Vector, cắt giấy, one-line                           | Chạy theo seek, không dùng `onFrame`                                    |
| [opentype.js](https://github.com/opentypejs/opentype.js)                                                    | MIT                                  | Chữ thành path: khắc, viết tay, one-line             | Hàm tiện ích, không cần adapter                                         |
| [simplex-noise](https://github.com/jwagner/simplex-noise.js)                                                | MIT                                  | Nhoè màu, giấy, rung tay                             | Dùng bộ sinh số có seed                                                 |
| [Matter.js](https://github.com/liabru/matter-js)                                                            | MIT                                  | Đồ chơi, vật lý, game show                           | Bước thời gian cố định, mô phỏng trước rồi tua theo frame               |
| [Rive](https://github.com/rive-app/rive-wasm)                                                               | MIT (runtime)                        | Nhân vật, UI hoạt hình                               | **Adapter mới** dùng `advance(dt)` theo seek                            |
| Lottie                                                                                                      | MIT                                  | Icon, nhân vật vector                                | Adapter `lottie` có sẵn                                                 |
| [Tone.js](https://github.com/Tonejs/Tone.js)                                                                | MIT                                  | Nhạc nền theo style (bộ gõ, ngũ cung cho style Việt) | `Tone.Offline` render ra WAV rồi đặt vào timeline                       |
| [p5.js](https://github.com/processing/p5.js)                                                                | LGPL-2.1                             | Generative                                           | Chế độ `noLoop`, vẽ theo seek; LGPL: không sửa và đóng gói lại thư viện |
| Theatre.js                                                                                                  | core Apache-2.0, studio AGPL-3.0     | Keyframe máy quay                                    | Chỉ dùng `@theatre/core` trong bản phát hành                            |
| LYGIA (shader)                                                                                              | Prosperity / Patron (không phải OSS) | Shader in ấn, nhiễu                                  | Chỉ dùng khi có license thương mại; nếu không thì tự viết shader        |

Kiểm tra lại license ở thời điểm đưa vào, vì license có thể đổi theo phiên bản.

### Skill nên dùng cùng (đã có trên máy hoặc trong repo)

- **`lemo-opuscar`**: nguồn style và cách "đạo diễn" một phim theo style; dùng để tham khảo khi viết `STYLE.md`.
- **`motion-doctrine`, `cut-the-curve`, `seam-craft`, `captions-overlay`** (trong `.claude/skills` của repo):
  luật chuyển động, kỹ thuật chuyển cảnh, caption dạng overlay. Đây là "house style" của upstream, nên `STYLE.md` của
  từng style ghi rõ chỗ nào giữ, chỗ nào đè lên.
- **`gsap-skills:*`**: timeline, plugin (SplitText, MorphSVG, DrawSVG), hiệu năng.
- **`2d-asset-forge`, `aseprite-pixel-forge`, `pixel-art-professional`**: asset nhân vật và đạo cụ cho style vẽ, pixel.
- **`directing-stickman-videos`, `baoyu-comic`**: style người que và truyện tranh, ứng viên thêm vào thư viện.
- **`brandkit`, `impeccable`**: khi style phải ăn khớp với nhận diện thương hiệu của khách.
- **`vietnamese-*`**: lời thoại, tiêu đề tiếng Việt cho phim.

## Giai đoạn và nghiệm thu

- **P0:** manifest + `style list/show/apply/check`, skill `/hf-os-styles`, 3 style port đầu (`watercolor`, `blueprint`,
  `swiss-motion`). Nghiệm thu: từ project trống, "làm phim 20 giây phong cách blueprint về X" ra MP4 qua được `check`,
  và người xem nhận ra phong cách trong một khung hình.
- **P1:** đủ đợt 1, `style new`, `style import opuscar --seeds`, adapter PixiJS, 2 style gốc Việt (`dong-ho`, `son-mai`).
- **P2:** bảng Phong cách trong Studio, đủ đợt 2, nhạc nền theo style bằng Tone.js.

## Rủi ro

- `STYLE.md` của Opuscar được chỉnh cho Claude Opus 5.5 (README của họ có nói). Với model khác, chất lượng có thể khác,
  nên mỗi style pack phải có demo và poster làm chuẩn đối chiếu.
- Style gốc Việt dùng hoạ tiết dân gian: tự vẽ lại, không chép tranh của nghệ nhân cụ thể.
