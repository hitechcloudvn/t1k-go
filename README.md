<p align="center"><img src="docs/presentation/images/banner-en.png" alt="t1k-go: Go client for the detection engine of HiTechCloud vCWAF"></p>

# t1k-go

**English** · [Tiếng Việt](README.vi.md)

`t1k-go` lets a Go program ask the [HiTechCloud vCWAF](https://github.com/hitechcloudvn/HiTechCloud_vCWAF) detector whether an HTTP request is an attack. It speaks the T1K protocol over a pool of connections and accepts a standard `*http.Request`. The Traefik plugin for vCWAF is built with it.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/t1k-go-en.pptx), [PDF](docs/presentation/t1k-go-en.pdf)

<p align="center"><img src="docs/presentation/images/features-en.png" alt="What the package does: Request check; Response check; Connection pool; Heartbeat; Health checks; Useful results"></p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Handler → Pool → Detect → Answer"></p>

## Installation

```bash
go get github.com/hitechcloudvn/t1k-go
```

## Usage

Create a detector client and check every HTTP request against a vCWAF detector. Full programs live in [examples](./examples) (the health-check variant is built with `go build -tags healthcheck ./examples`).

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

## Health check

Set a `HealthCheckConfig` to probe detector endpoints over the HTTP or T1K protocol (see [examples/enable_health_check.go](./examples/enable_health_check.go)).

## License

See [License](./License).

## Project documents

[License](License) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
