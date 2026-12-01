# HyperFrames OS (hf-os)

Fork độc lập của [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) (Apache-2.0).
Thư mục `os/` là phần **của riêng fork**: định hướng, đặc tả tính năng, quy trình đồng bộ upstream
và sổ ghi các chỗ fork sửa vào code upstream.

## Định hướng

| #     | Tính năng                     | Một dòng                                                                                                 | Đặc tả                                                                             |
| ----- | ----------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| OS-01 | Offline-first / self-hosted   | Chạy trọn vòng init → lint → check → render không cần HeyGen cloud, không gửi telemetry                  | [features/OS-01-offline-first.md](features/OS-01-offline-first.md)                 |
| OS-02 | Tiếng Việt                    | Studio có giao diện tiếng Việt; caption, ASR, TTS, font xử lý tiếng Việt có dấu đúng                     | [features/OS-02-tieng-viet.md](features/OS-02-tieng-viet.md)                       |
| OS-03 | Thương hiệu & phát hành riêng | Tên, CLI, version, CI và kênh release riêng, vẫn merge được upstream                                     | [features/OS-03-thuong-hieu-phat-hanh.md](features/OS-03-thuong-hieu-phat-hanh.md) |
| OS-04 | Style Library                 | Thư viện phong cách phim mở (kiểu Lemo-Opuscar) thay cho style template trả phí, cộng các style gốc Việt | [features/OS-04-style-library.md](features/OS-04-style-library.md)                 |
| OS-05 | VFX                           | Shader nền và chất liệu (glsl-studies), hậu kỳ, hạt, VFX trên footage bằng AI local, element Blender     | [features/OS-05-vfx.md](features/OS-05-vfx.md)                                     |

Các tính năng có thể thêm sau 5 hướng này (OS-10 trở đi) nằm trong [BACKLOG.md](BACKLOG.md).

Thứ tự làm đề xuất (mỗi mốc ra được bản dùng được; input, output và điều kiện nghiệm thu của từng mốc ở [MILESTONES.md](MILESTONES.md)):

1. **M0 – Nền móng.** Đồng bộ upstream, tài liệu này, tắt các workflow chỉ dành cho HeyGen (xem OS-03).
2. **M1 – Riêng tư & phong cách.** OS-01 P0 (tắt telemetry ở bản build), OS-01 P1 (profile offline);
   OS-04 P0 (manifest, `style list/show/apply`, 3 style port đầu tiên, skill).
3. **M2 – Tiếng Việt.** OS-02 P0 (khung i18n Studio, dịch các màn chính), kiểm glyph tiếng Việt cho caption, mặc định ASR cho `--language vi`.
4. **M3 – Phát hành & VFX.** OS-03 (CLI `hf-os` lên npm/GitHub Releases); OS-04 P1 (thêm style, style gốc Việt, adapter PixiJS);
   OS-05 P0 (VFX pack, nhập glsl-studies, lệnh `vfx`).
5. **M4 – Tự chủ media & render.** Render server tự host, TTS tiếng Việt local, bộ chọn style trong Studio;
   OS-05 P1–P2 (hậu kỳ, hạt, bảng Effects trong Studio).
6. **M5 – VFX trên footage.** OS-05 P3–P4 (mask, chiều sâu, tracking bằng AI local; element Blender).

## Mô hình nhánh và đồng bộ upstream

- `origin` = fork này, `upstream` = heygen-com/hyperframes.
- `main` là nhánh sản phẩm của fork. Không rebase `main`; upstream vào bằng **merge commit**, nên lịch sử của cả hai bên được giữ.
- Tính năng làm trên nhánh `os/<tên>` rồi merge vào `main`.
- Đồng bộ upstream (nên làm mỗi lần upstream ra release):

  ```bash
  git fetch upstream
  git switch -c sync/upstream-v0.10.2 main
  git merge upstream/main          # giải conflict theo PATCHES.md
  bun install && bun run build && bun run test
  # PR sync/upstream-* → main
  ```

- Version của fork: `<version upstream>-os.<n>`, ví dụ `0.10.1-os.1`.

## Quy tắc để merge upstream không đau

1. **Code của fork nằm ở đường dẫn của fork**: `os/`, `packages/*/src/os/`, `skills/hf-os-*`, `scripts/os/`.
   Upstream không bao giờ đụng vào đó, nên không có conflict.
2. **Sửa file upstream ít nhất có thể**: một dòng đăng ký lệnh, một hook gọi sang `os/`, không viết logic ngay trong file upstream.
3. **Mọi chỗ sửa file upstream có comment `hf-os:`** và một dòng trong [PATCHES.md](PATCHES.md). Khi merge
   upstream, `git grep "hf-os:"` cho ra đúng danh sách cần kiểm.
4. **Không sửa test của upstream để cho qua.** Nếu thay đổi của fork làm hỏng test upstream thì thiết kế lại để
   test upstream vẫn chạy nguyên trạng (ví dụ dùng define lúc build thay vì sửa hằng số trong source; xem OS-01).
5. Commit theo Conventional Commits (repo bật commitlint), scope `os`: `feat(os): ...`, `fix(os): ...`.

## Ghi chú môi trường

- Repo khoá `bun` 1.4.4. Máy chưa có bun thì chạy qua `npx -y bun@1.4.4 <lệnh>`. Hook lefthook gọi `bun` trực tiếp, nên muốn commit qua hook thì cần bun trên PATH.
- Lúc clone, git-lfs báo 35 file "should have been pointers" (các `compiled.html` trong `packages/producer/tests`). Lỗi này có từ upstream, không ảnh hưởng build.
