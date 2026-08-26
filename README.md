基于 Go 实现的水泥熟料窑调度 Web 项目，一款后端服务，处理预热器风机设定、出站指令与熟料批次状态流转。

# ClinkerKiln Pre

水泥熟料窑 / 预热器风机指令调度投递

Read `PROJECT.md` for the product scope, who uses it, and what the records mean. This is not a generic CMS.

## Run

```bash
set GOTOOLCHAIN=local
set CGO_ENABLED=0
go test ./... -count=1
go run ./cmd/server -addr 127.0.0.1:8080 -db ./data.sqlite
go run ./cmd/seed -db ./data.sqlite
```

Open http://127.0.0.1:8080/ for the console.
