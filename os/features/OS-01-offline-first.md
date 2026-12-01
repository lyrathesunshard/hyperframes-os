# OS-01 · Offline-first / self-hosted

## Mục tiêu

Bản build của hf-os chạy trọn vòng `init → lint → check → preview → render` trên một máy không có mạng ra ngoài,
mặc định không gửi dữ liệu nào đi đâu. Lời gọi mạng chỉ xảy ra khi người dùng tự yêu cầu (tải model, tải font,
`npm install`), và lời gọi nào cũng có cách trỏ sang máy chủ tự host.

**Không làm:** viết lại cloud render của HeyGen; gỡ hẳn code cloud khỏi repo (giữ để merge upstream được, chỉ tắt).

## Hiện trạng (đã khảo sát ở upstream v0.10.1)

| Đường ra mạng                                                                | Ở đâu                                                                                                                                                         | Công tắc có sẵn                                                                                                                                                               |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Telemetry PostHog (CLI)                                                      | `packages/cli/src/telemetry/posthogKey.ts`, `transport.ts`                                                                                                    | `HYPERFRAMES_NO_TELEMETRY`, `DO_NOT_TRACK`; key không có tiền tố `phc_` = `telemetry_disabled_build` (`policy.ts`); `DEFAULT_CONFIG.telemetryEnabled` (`telemetry/config.ts`) |
| Telemetry media-use                                                          | `packages/cli/src/media-use/lib/telemetry.mjs`, bản sao ở `skills/media-use/scripts/lib/telemetry.mjs` (sinh bằng `scripts/generate-skill-module-copies.mjs`) | Biến môi trường như trên; `telemetryEnabled: false` trong config dùng chung                                                                                                   |
| Telemetry Studio                                                             | `packages/studio/src/telemetry/{client,policy}.ts`, `packages/studio/src/utils/studioTelemetry.ts`                                                            | `VITE_HYPERFRAMES_NO_TELEMETRY` lúc build; `navigator.doNotTrack`                                                                                                             |
| Đăng nhập HeyGen                                                             | `packages/cli/src/auth/config.ts` (`api2.heygen.com`, `app.heygen.com`)                                                                                       | `HYPERFRAMES_OAUTH_*_URL`                                                                                                                                                     |
| Cloud render, billing, publish, share, templates Pro, usage beacon, feedback | `packages/cli/src/cloud/`, `heygen/v3.ts`, `commands/{cloud,billing,publish,share,events,feedback}.ts`, `share/uploadOrigins.ts`                              | Không có công tắc chung                                                                                                                                                       |
| Engine HeyGen trong media-use / ASR                                          | `media-use/lib/heygen-cli.mjs`, `transcribe --engine heygen`                                                                                                  | Chọn engine khác bằng tay                                                                                                                                                     |
| Kiểm tra bản mới                                                             | `packages/cli/src/utils/updateCheck.ts` (`registry.npmjs.org`)                                                                                                | —                                                                                                                                                                             |
| Registry khối (`hyperframes add`)                                            | `packages/cli/src/registry/remote.ts` → `raw.githubusercontent.com/heygen-com/hyperframes/main/registry`                                                      | —                                                                                                                                                                             |
| Cài skill                                                                    | `packages/cli/src/utils/skillsManifest.ts` (`DEFAULT_REPO_SLUG = "heygen-com/hyperframes"`)                                                                   | —                                                                                                                                                                             |
| Trang docs                                                                   | `docs/docs.json`, `docs/download-attribution.js` (PostHog của docs)                                                                                           | Chỉ ảnh hưởng nếu fork tự deploy docs                                                                                                                                         |

**Bài học đã thử:** xoá trắng key PostHog trong source làm hỏng 22 test telemetry của CLI
(`telemetry/client*.test.ts`) và nhiều test trong `media-use/lib/telemetry.test.mjs`, vì các test đó dựa vào key thật để chạy
đường gửi. Không đi hướng này (quy tắc 4 trong `os/README.md`).

## Thiết kế

### P0 · Telemetry tắt ở bản build (test upstream giữ nguyên)

- **CLI:** `posthogKey.ts` đọc một define lúc build, thiếu define thì dùng key upstream:

  ```ts
  // hf-os: shipped builds define __HF_OS_POSTHOG_KEY__ ("" = telemetry off); tests and dev see the upstream key.
  declare const __HF_OS_POSTHOG_KEY__: string | undefined;
  export const POSTHOG_API_KEY =
    typeof __HF_OS_POSTHOG_KEY__ === "string" ? __HF_OS_POSTHOG_KEY__ : "phc_…";
  ```

  `packages/cli/tsup.config.ts` thêm `__HF_OS_POSTHOG_KEY__: JSON.stringify(process.env.HF_OS_POSTHOG_KEY ?? "")`
  vào `define`. Vitest không có define nên test thấy key upstream; bản build có `""`, nên `policy.ts` trả về
  `telemetry_disabled_build`. Ai muốn đo bằng PostHog của mình thì build với `HF_OS_POSTHOG_KEY=phc_…`.

- **Studio:** script build của Studio đặt `VITE_HYPERFRAMES_NO_TELEMETRY=1` (đường có sẵn trong `policy.ts`).
- **media-use:** script chạy độc lập, không qua bundler. Bản CLI hf-os ghi `telemetryEnabled: false` vào config
  dùng chung ở lần chạy đầu, và media-use đã tôn trọng giá trị này. Thêm một test của fork kiểm tra điều đó.
- **Nghiệm thu:** `hyperframes telemetry status` của bản build báo telemetry tắt, nguồn `telemetry_disabled_build`;
  test upstream vẫn xanh; test fork chặn `fetch` tới `*.posthog.com` khi chạy bản build.

### P1 · Profile offline

- Module của fork: `packages/cli/src/os/profile.ts`, export `osProfile()` trả về
  `{ offline: boolean; registrySource: "local" | "fork" | "upstream"; updateSource: "off" | "fork" }`.
  Mặc định `offline: true`; `HF_OS_ONLINE=1` bật lại các tính năng cloud của HeyGen.
- Các lệnh cloud (`auth`, `cloud`, `billing`, `publish`, `share`, `templates`, `events`, `feedback`) gọi
  `requireOnline("<tên>")` ở đầu: profile offline thì exit 1 kèm thông báo
  "Tính năng HeyGen cloud đang tắt trong hf-os. Đặt HF_OS_ONLINE=1 để bật." Dùng `jsonFailure()` cho `--json`
  (theo `packages/cli/AGENTS.md`; `cli.agentMode.test.ts` sẽ tự kiểm).
- `hyperframes add` đọc registry từ thư mục `registry/` của chính repo/bản cài, hoặc từ raw GitHub của fork
  (`registrySource`), không đọc từ `heygen-com/hyperframes/main`.
- Kiểm tra bản mới: tắt, hoặc đọc GitHub Releases của fork (gộp với OS-03).
- Engine mặc định của media-use và `transcribe` không bao giờ là `heygen` trong profile offline.
- **Nghiệm thu:** trên máy chặn hết mạng ra ngoài (firewall), các lệnh `init`, `lint`, `check`, `snapshot`,
  `render`, `add <block>` chạy được; các lệnh cloud báo lỗi rõ ràng, exit 1.

### P2 · Render tự host

- Có sẵn để dựa vào: `packages/gcp-cloud-run`, `packages/aws-lambda`, `Dockerfile.test`, producer có distributed render.
- Lệnh của fork `hf-os render-server` (HTTP, một hàng đợi, chạy producer trong Docker), và
  `render --remote <url>` gửi project tới server đó. Hợp với máy render chung trong mạng LAN của team.

### P3 · Media local

- TTS: Kokoro (có sẵn) cho tiếng Anh và một số ngôn ngữ; tiếng Việt xem OS-02.
- ASR: whisper / parakeet (có sẵn).
- Sinh ảnh/video: một provider tuỳ chọn trỏ tới ComfyUI hoặc máy chủ tương thích OpenAI do người dùng tự host;
  không bật mặc định.

## Rủi ro

- Lệnh cloud thay đổi liên tục ở upstream. Giữ phần sửa file upstream ở mức một dòng `requireOnline()` để conflict dễ giải.
- Skill upstream nhắc tới `auth login`, `billing`... Skill chạy trên bản fork phải được báo profile offline
  (xem OS-03, phần skill).
