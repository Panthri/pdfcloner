# PDFCloner — System Architecture

> Based on: ["How a Tiny Go App Pays My Rent"](https://medium.com/@ancilartech/how-a-tiny-go-app-pays-my-rent-a-practical-guide-for-builders-43481e4c01c0)

A minimal PDF invoice generation API built in Go (~300 lines) that earns $1,500–$2,000/month.

---

## High-Level Architecture

```
                        ┌─────────────────────────────────┐
                        │           CLIENT LAYER           │
                        │  Freelancers / Agencies / Apps   │
                        └────────────────┬────────────────┘
                                         │ HTTPS POST /invoice
                                         ▼
                        ┌─────────────────────────────────┐
                        │         NGINX (Reverse Proxy)    │
                        │  - TLS termination (HTTPS only)  │
                        │  - Rate limiting                 │
                        │  - API key header validation     │
                        └────────────────┬────────────────┘
                                         │
                                         ▼
                        ┌─────────────────────────────────┐
                        │       GO APPLICATION SERVER      │
                        │         (Port 8080)              │
                        │                                  │
                        │  ┌──────────┐  ┌─────────────┐  │
                        │  │ main.go  │  │  handler.go │  │
                        │  │ HTTP     │─▶│  POST route │  │
                        │  │ server   │  │  /invoice   │  │
                        │  └──────────┘  └──────┬──────┘  │
                        │                        │         │
                        │                        ▼         │
                        │               ┌─────────────┐    │
                        │               │generator.go │    │
                        │               │ gofpdf lib  │    │
                        │               │ PDF builder │    │
                        │               └──────┬──────┘    │
                        └──────────────────────┼───────────┘
                                               │
                                               ▼
                        ┌─────────────────────────────────┐
                        │        PDF RESPONSE              │
                        │  Returns binary PDF to client    │
                        └─────────────────────────────────┘
```

---

## File Structure (~300 lines total)

```
pdfcloner/
├── go.mod          # Module definition, imports gofpdf
├── main.go         # HTTP server setup, listens on :8080
├── handler.go      # POST /invoice route, input validation
└── generator.go    # PDF creation logic, response delivery
```

---

## Request Flow

```
1. Client sends POST /invoice
   └── JSON body: { name, items[], amounts[], due_date }

2. NGINX
   ├── Validates API key (X-API-Key header)
   ├── Rate limits per key
   └── Forwards to Go server on :8080

3. handler.go
   ├── Parses + validates input
   └── Calls generator.go

4. generator.go
   ├── Builds PDF using gofpdf
   └── Returns binary PDF in HTTP response

5. Client receives PDF file
```

---

## Infrastructure Stack

| Layer          | Technology                        |
|----------------|-----------------------------------|
| Language       | Go 1.21+                          |
| PDF Library    | `gofpdf`                          |
| HTTP Framework | `net/http` (stdlib)               |
| Reverse Proxy  | NGINX                             |
| Containerized  | Docker                            |
| CI/CD          | GitHub Actions                    |
| Security Scan  | `govulncheck`                     |
| Monitoring     | Lightweight (uptime + logs)       |

---

## Performance vs Node.js (post-migration)

| Metric         | Node.js | Go      | Improvement |
|----------------|---------|---------|-------------|
| Memory usage   | ~120MB  | ~35MB   | 70% less    |
| Cold start     | ~800ms  | ~80ms   | 90% faster  |
| Binary size    | N/A     | single binary | Deploy anywhere |

---

## Monetization Models

```
┌─────────────────────────────────────────────────────┐
│                  REVENUE STREAMS                    │
│                                                     │
│  1. Usage-Based      → Pay per invoice generated   │
│  2. Subscription     → Monthly tiers w/ limits     │
│  3. White-Label API  → Partners embed your API     │
│                                                     │
│  Total: ~$1,500–$2,000/month                        │
└─────────────────────────────────────────────────────┘
```

---

## Security Checklist

- [x] Input validation on all POST fields
- [x] Rate limiting via NGINX
- [x] HTTPS-only (no plain HTTP)
- [x] API key authentication (`X-API-Key` header)
- [x] Regular vulnerability scanning with `govulncheck`

---

## Key Design Principles

> "Solve one problem extremely well. Launch early. Stay simple."

- **One job**: Generate PDFs. Nothing else.
- **No database**: Stateless — generate and return.
- **No framework**: Go's stdlib `net/http` is enough.
- **Single binary**: `go build` → deploy anywhere.
- **Concurrency for free**: Go handles it natively.
