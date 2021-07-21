

## How to Build

1. Prepare distro resources
```
/distro_resource
|- distribution.go     // All distribution texts
|- favicon.ico         // Browser tab icon
|- logo-icon-light.svg // Logo on the top of sidebar
|- logo.svg            // Logo on the signin page
```

```go
// distrobution.go
// +build dashboard_distro

package distro

var Resource = map[string]interface{}{
	"tidb":    "TiDB",
	"tikv":    "TiKV",
	"tiflash": "TiFlash",
	"pd":      "PD",
}
```
