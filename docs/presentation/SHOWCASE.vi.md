<p align="center"><img src="images/banner-vi.png" alt="t1k-go"></p>

# Showcase: t1k-go

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Thư viện Go gọi bộ phát hiện của HiTechCloud vCWAF.

Tải về: [PowerPoint](t1k-go-vi.pptx) · [PDF](t1k-go-vi.pdf)

## Kiểm tra tường lửa trong middleware của bạn

| Trước đây | Với dự án này |
| --- | --- |
| Chỉ proxy đứng trước mới dùng được bộ phát hiện | Máy chủ Go nào cũng gọi được từ handler |
| Phải tự viết giao thức nhị phân | Một hàm nhận *http.Request và trả kết quả |
| Bộ phát hiện chết chỉ biết khi yêu cầu lỗi | Có thể theo dõi định kỳ qua HTTP hoặc T1K |

## Gói này làm được gì

<img src="images/features-vi.png" alt="Kiểm yêu cầu; Kiểm phản hồi; Nhóm kết nối; Giữ kết nối; Kiểm tra sức khoẻ; Kết quả dễ dùng">

## Một lần kiểm, từng bước

<img src="images/flow-vi.png" alt="Handler → Nhóm kết nối → Phát hiện → Trả lời">

## Các gói và ví dụ

| Thành phần | Nhiệm vụ |
| --- | --- |
| server.go | Client gồm nhóm kết nối, giữ kết nối và hàm phát hiện |
| detection/ | Kiểu dữ liệu yêu cầu, phản hồi và kết quả |
| health_check.go | Thăm dò nền và số liệu |
| examples/ | Chương trình đầy đủ, có và không có kiểm tra sức khoẻ |

## Dùng trong máy chủ Go

1. Thêm module bằng go get
2. Đặt DETECTOR_ADDR là địa chỉ bộ phát hiện, ví dụ detector:8000
3. Tạo một client lúc khởi động và dùng chung cho các handler
4. Chọn cách xử lý khi hàm kiểm trả về lỗi

```bash
go get github.com/hitechcloudvn/t1k-go

server, err := t1k.NewWithPoolSizeWithTimeout(
    os.Getenv("DETECTOR_ADDR"), 10, 10*time.Second)

res, err := server.DetectHttpRequest(r)
if err == nil && res.Blocked() {
    http.Error(w, res.EventID(), res.StatusCode())
}
```

## Phần bạn phải quyết định

- **Tự xử lý lỗi.** Thư viện trả lỗi về, mã của bạn chọn chặn hay cho qua
- **Phải có bộ phát hiện.** Gói này không chứa luật phát hiện nào
- **Kiểm tra sức khoẻ cần cấu hình.** Chỉ thăm dò sau khi bạn đặt HealthCheckConfig

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](t1k-go-vi.pdf)
