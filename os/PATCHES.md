# Sổ ghi chỗ sửa vào file upstream

Mỗi lần fork sửa một file không nằm trong đường dẫn của fork (xem `os/README.md`, quy tắc 1), thêm một dòng ở đây
và đặt comment `hf-os:` tại chỗ sửa. Khi merge upstream, đối chiếu bảng này với `git grep -n "hf-os:"`.

| File        | Sửa gì                                            | Vì sao                                     | Tính năng |
| ----------- | ------------------------------------------------- | ------------------------------------------ | --------- |
| `CLAUDE.md` | Thêm khối ghi chú đầu file trỏ tới `os/README.md` | Agent làm việc trong repo biết đây là fork | M0        |
