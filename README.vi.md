<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="t1k-go: Thư viện Go gọi bộ phát hiện của HiTechCloud vCWAF"></p>

# t1k-go

[English](README.md) · **Tiếng Việt**

`t1k-go` giúp chương trình Go hỏi bộ phát hiện của [HiTechCloud vCWAF](https://github.com/hitechcloudvn/HiTechCloud_vCWAF) xem một yêu cầu HTTP có phải tấn công không. Thư viện nói giao thức T1K qua một nhóm kết nối và nhận thẳng `*http.Request` chuẩn. Plugin Traefik của vCWAF được viết bằng thư viện này.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/t1k-go-vi.pptx), [PDF](docs/presentation/t1k-go-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Gói này làm được gì: Kiểm yêu cầu; Kiểm phản hồi; Nhóm kết nối; Giữ kết nối; Kiểm tra sức khoẻ; Kết quả dễ dùng"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Handler → Nhóm kết nối → Phát hiện → Trả lời"></p>

## Cài đặt

```bash
go get github.com/hitechcloudvn/t1k-go
```

## Sử dụng

Tạo một client detector và kiểm tra từng HTTP request với detector vCWAF. Các chương trình đầy đủ nằm trong [examples](./examples) (biến thể health-check được build với `go build -tags healthcheck ./examples`).

```go
package main

import (
	"fmt"
	"net/http"
	"os"
	"time"

	t1k "github.com/hitechcloudvn/t1k-go"
)

func main() {
	server, err := t1k.NewWithPoolSizeWithTimeout(os.Getenv("DETECTOR_ADDR"), 10, 10*time.Second)
	if err != nil {
		panic(err)
	}
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		res, err := server.DetectHttpRequest(r)
		if err != nil {
			http.Error(w, err.Error(), http.StatusInternalServerError)
			return
		}
		if res.Blocked() {
			http.Error(w, fmt.Sprintf("blocked event id %s", res.EventID()), res.StatusCode())
			return
		}
		_, _ = w.Write([]byte("allowed"))
	})
	_ = http.ListenAndServe(":80", nil)
}
```

## Kiểm tra sức khỏe (Health check)

Cấu hình `HealthCheckConfig` để thăm dò các detector theo giao thức HTTP hoặc T1K (xem [examples/enable_health_check.go](./examples/enable_health_check.go)).

## Giấy phép

Xem [License](./License).

## Tài liệu dự án

[Giấy phép](License) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
