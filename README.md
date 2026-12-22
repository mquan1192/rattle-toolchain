# rattle-toolchain

Script dựng compiler [Rattle](https://github.com/anthropics/rattle) từ mã nguồn trên GitHub Actions
miễn phí, để tải về dùng thay vì phải dựng lại 4–6 giờ. Bản dựng không chính thức, không phải của
Anthropic. Repo này không chứa mã của dự án nào khác.

## Cách chạy

- Workflow [`build`](.github/workflows/build.yml) tự chạy khi repo chuyển sang public, hoặc bấm **Run workflow**.
- Repo private thì job tự bỏ qua, không tốn phút miễn phí.
- Commit nguồn được ghim trong `RATTLE_COMMIT`. Compiler chỉ được đưa lên Releases khi SHA-256 trùng
  `EXPECTED_SHA256`, mã do nhiều người dựng độc lập báo ở
  [anthropics/rattle#13](https://github.com/anthropics/rattle/issues/13) (Anthropic chưa xác nhận).
  Đổi commit thì phải đổi cả hai giá trị.

## Lưu ý

Rattle là bản research preview: không bảo trì, chưa audit bảo mật, tác giả khuyên không dùng cho
production. Compiler chỉ chạy trên Linux x86-64 có AVX2. Giấy phép của Rattle: Apache-2.0, kèm trong
mỗi Release.
