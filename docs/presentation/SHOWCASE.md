<p align="center"><img src="images/banner-en.png" alt="t1k-go"></p>

# t1k-go: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Go client for the detection engine of HiTechCloud vCWAF.

Download: [PowerPoint](t1k-go-en.pptx) · [PDF](t1k-go-en.pdf)

## A firewall check in your own middleware

| Before | With this project |
| --- | --- |
| Only a proxy in front can use the detector | Any Go server can call it from a handler |
| You would have to write the binary protocol yourself | One call takes an *http.Request and returns a result |
| A dead detector is noticed when requests fail | Health checks can watch it over HTTP or T1K |

## What the package does

<img src="images/features-en.png" alt="Request check; Response check; Connection pool; Heartbeat; Health checks; Useful results">

## One check, step by step

<img src="images/flow-en.png" alt="Handler → Pool → Detect → Answer">

## Packages and examples

| Part | What it does |
| --- | --- |
| server.go | Client with pool, heartbeat and detection calls |
| detection/ | Request, response and result types |
| health_check.go | Background probes and their statistics |
| examples/ | Complete programs, with and without health checks |

## Use it in a Go server

1. Add the module with go get
2. Set DETECTOR_ADDR to the detector, for example detector:8000
3. Create one client at start-up and share it between handlers
4. Decide what happens when the check returns an error

```bash
go get github.com/hitechcloudvn/t1k-go

server, err := t1k.NewWithPoolSizeWithTimeout(
    os.Getenv("DETECTOR_ADDR"), 10, 10*time.Second)

res, err := server.DetectHttpRequest(r)
if err == nil && res.Blocked() {
    http.Error(w, res.EventID(), res.StatusCode())
}
```

## Decisions left to you

- **Errors are yours to handle.** The library returns the error, your code chooses to block or let the request pass
- **A detector is required.** The package contains no detection rules of its own
- **Health check needs setup.** Probes run only after you set HealthCheckConfig

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](t1k-go-en.pdf)
