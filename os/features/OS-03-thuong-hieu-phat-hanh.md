# OS-03 · Thương hiệu và phát hành riêng

## Mục tiêu

hf-os có tên, lệnh CLI, version và kênh phát hành của riêng nó, để người dùng cài bản fork mà không nhầm với
`hyperframes` trên npm, trong khi fork vẫn merge được upstream đều đặn.

## Việc cần quyết trước (chủ repo)

1. **Tên sản phẩm.** Apache-2.0 (mục 6) không cho quyền dùng nhãn hiệu. "HyperFrames" và "HeyGen" là tên của
   HeyGen, nên tên phát hành tốt nhất là một tên khác hẳn, ghi kèm "dựa trên HyperFrames". Tên repo
   `hyperframes-os` dùng nội bộ thì được; khi ra công khai nên đổi. Đây là gợi ý thực hành, không phải tư vấn pháp lý.
2. **Scope npm** (ví dụ `@<scope>/cli`) và tên lệnh (đề xuất `hf-os`).
3. Phát hành lên npm, chỉ GitHub Releases, hay cả hai.

## Hiện trạng

- 16 workspace `@hyperframes/*`; CLI phụ thuộc 11 trong số đó qua `workspace:*`, nhưng tsup bundle producer và
  engine thẳng từ source (`packages/cli/tsup.config.ts`).
- Bin: `hyperframes`, `hyperframes-localize-fonts` (`packages/cli/package.json`).
- Có sẵn script version và release: `scripts/set-version.ts`, `scripts/release-prepare.ts`, `.github/workflows/publish.yml`.
- Có 426 chỗ trong `skills/**/*.md` gọi `npx hyperframes …`. Nếu không xử lý, agent sẽ chạy **CLI của upstream**
  từ npm thay vì CLI của fork.
- `hyperframes skills update` cài skill từ release tag của `heygen-com/hyperframes`
  (`packages/cli/src/utils/skillsManifest.ts`); `hyperframes add` đọc registry từ `main` của upstream
  (`packages/cli/src/registry/remote.ts`).
- 28 workflow trong `.github/workflows`, nhiều cái cần secret của HeyGen (publish npm, catalog, ClawHub, MCP registry, Lambda).

## Thiết kế

### Giữ tên nội bộ, đổi tên lúc đóng gói

- **Không** đổi tên `@hyperframes/*` trong `package.json` của các workspace. Đổi tên ở đó thì mỗi lần upstream
  sửa `package.json` hay import là một conflict.
- `scripts/os/pack.mjs` (của fork): build, chép `packages/cli` ra thư mục staging, đổi `name`, `bin`, `version`,
  `repository`, `homepage`, bỏ các dependency `@hyperframes/*` đã được bundle, rồi `npm pack`. Có test: tarball
  cài vào thư mục trống chạy được `hf-os --version`, `hf-os init`, `hf-os render`.
- Giai đoạn 1 chỉ phát hành **một package CLI** (đã gồm Studio). SDK, player, producer phát hành sau, nếu có người cần.

### Lệnh và skill

- Bin `hf-os` trỏ vào cùng entry với `hyperframes`; giữ luôn bin `hyperframes` trong bản cài của fork để skill cũ vẫn chạy.
- Skill của upstream gọi `npx hyperframes`. Hai cách:
  - (a) Các skill đã quy ước mọi `npx hyperframes …` nghĩa là
    `node <SKILLS>/hyperframes/scripts/plugin-cli.mjs …`. Launcher này chạy `hyperframes@>=0.9.80` từ npm
    (hằng `STANDALONE_CLI`) hoặc bản được ghim trong `plugin.json`, `.claude-plugin/plugin.json`... Sửa đúng một chỗ:
    `STANDALONE_CLI` trỏ sang package của fork (ghi vào `PATCHES.md`), và các manifest plugin ghim version của fork.
  - (b) Bước đóng gói skill (`scripts/os/pack-skills.mjs`) thay `npx hyperframes` bằng `npx <tên package fork>`
    trong cả 426 chỗ.

  Đề xuất (a): một dòng sửa thay vì 426.

- `skillsManifest.ts`: `DEFAULT_REPO_SLUG` lấy từ profile của fork (`osProfile()`), trỏ về repo fork.

### Version và kênh cập nhật

- `<upstream>-os.<n>`: `0.10.1-os.1`, `0.10.1-os.2`, sau khi merge upstream 0.10.2 thì `0.10.2-os.1`.
- Kiểm tra bản mới đọc GitHub Releases của fork (gộp với OS-01 P1), không đọc npm `hyperframes`.

### CI

- **Tắt trong GitHub UI** (Actions → workflow → Disable) những workflow chỉ dành cho HeyGen: `publish.yml`,
  `catalog-publish.yml`, `catalog-previews.yml`, `sync-skills-to-clawhub.yml`, `publish-mcp-registry.yml`,
  `mcp-registry-watch.yml`, `lambda-*.yml`, `canary-sunset.yml`, `docs.yml`, `pr-captures.yml`, `comments.yml`.
  Tắt bằng UI thì không sửa file, nên không có conflict khi merge.
- Giữ: `ci.yml`, `codeql.yml`, `regression.yml`, `windows-render.yml`.
- Workflow của fork đặt tên `os-*.yml`: `os-ci.yml` (test của fork, `i18n-check`, `style check`),
  `os-release.yml` (chạy `pack.mjs` khi push tag `v*-os.*`, tải tarball lên GitHub Releases, tuỳ chọn publish npm).
- `os-upstream-watch.yml` (tuỳ chọn): mỗi tuần mở issue khi upstream có release mới.

### Bề mặt hiển thị

- README: thêm một khối đầu trang nói đây là fork, khác gì upstream, cài thế nào; phần còn lại giữ nguyên để dễ merge.
- Studio: tên, logo, link "Download", link feedback lấy từ một file cấu hình của fork (`packages/studio/src/os/brand.ts`).
- Giữ `LICENSE`; thêm `NOTICE` ghi nguồn gốc HyperFrames và các thay đổi của fork (Apache-2.0 mục 4).

## Nghiệm thu

- Tag `v0.10.1-os.1` tạo GitHub Release có tarball; cài tarball trên máy sạch, chạy `hf-os init demo && cd demo && hf-os render` ra MP4.
- Agent chạy skill trong project đó gọi đúng CLI của fork (kiểm bằng `hf-os --version` trong log).
