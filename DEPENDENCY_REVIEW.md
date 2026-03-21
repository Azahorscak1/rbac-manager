# Dependency Review — rbac-manager

**Date:** 2026-03-21
**Go version in go.mod:** 1.25.5

---

## Critical Issues

### 1. `k8s.io/klog` v1.0.0 — Deprecated, should migrate to v2

**Severity: High**

The project directly depends on `k8s.io/klog` v1.0.0 (imported in `cmd/manager/main.go:29`), which has been deprecated for years. Meanwhile, `k8s.io/klog/v2` v2.130.1 is already present as an indirect dependency pulled in by the Kubernetes client libraries.

Having both klog v1 and v2 in the dependency tree means:
- Two separate logging backends are active simultaneously
- Potential duplicate flag registration issues
- Inconsistent log output behavior

**Usage:** The only usage is `klog.InitFlags(nil)` in `cmd/manager/main.go:46`.

**Recommended fix:** Replace the import from `"k8s.io/klog"` to `"k8s.io/klog/v2"` and update the `InitFlags` call. The API is compatible. Then remove `k8s.io/klog v1.0.0` from `go.mod` and run `go mod tidy`.

---

## Direct Dependencies Status

| Module | Current | Status | Notes |
|--------|---------|--------|-------|
| `github.com/go-logr/logr` | v1.4.3 | OK | Recent |
| `github.com/prometheus/client_golang` | v1.23.2 | OK | Recent |
| `github.com/stretchr/testify` | v1.11.1 | OK | Recent |
| `k8s.io/api` | v0.34.3 | OK | Aligned with controller-runtime v0.22.4 |
| `k8s.io/apimachinery` | v0.34.3 | OK | Aligned with controller-runtime v0.22.4 |
| `k8s.io/client-go` | v0.34.3 | OK | Aligned with controller-runtime v0.22.4 |
| `k8s.io/klog` | v1.0.0 | **DEPRECATED** | Migrate to `k8s.io/klog/v2` (see above) |
| `sigs.k8s.io/controller-runtime` | v0.22.4 | OK | Recent |

**Note:** The Kubernetes libraries (`k8s.io/api`, `k8s.io/apimachinery`, `k8s.io/client-go`) must stay version-aligned with each other and with `controller-runtime`. Do not update them independently.

---

## Indirect Dependencies — Notable Items

| Module | Current | Concern |
|--------|---------|---------|
| `github.com/evanphx/json-patch` | v5.7.0+incompatible | Pre-Go-modules package; `json-patch/v5` v5.9.11 also present. Two versions coexist in the dep tree. |
| `github.com/gogo/protobuf` | v1.3.2 | Maintenance mode; ecosystem migrating to `google.golang.org/protobuf` (already at v1.36.11). Pulled in by Kubernetes libs — will be resolved upstream over time. |
| `github.com/modern-go/concurrent` | v0.0.0-20180306012644 | Pseudo-version from 2018. Pulled in by `json-iterator/go`. Low risk but unmaintained. |
| `github.com/munnerz/goautoneg` | v0.0.0-20191010083416 | Pseudo-version from 2019. Pulled in by Kubernetes libs. |

These indirect dependencies are controlled by upstream Kubernetes libraries and will be updated when the Kubernetes dependency set is bumped. No immediate action required.

---

## Documentation Site (`docs/package.json`)

The documentation site uses VuePress v1, which is **end-of-life/unmaintained**.

| Package | Current | Latest (v1 line) | Notes |
|---------|---------|-------------------|-------|
| `vuepress` | ^1.9.7 | 1.9.10 | VuePress v1 is EOL; v2 is at 2.0.0-rc.27 |
| `vuepress-plugin-check-md` | 0.0.2 | 0.0.3 | Pinned exact version, one patch behind |
| `vuepress-plugin-clean-urls` | ^1.1.1 | 1.1.2 | One patch behind |
| `vuepress-plugin-redirect` | ^1.2.5 | 1.2.5 | Up to date within v1 line |

**Recommendation:** Consider migrating the docs site to **VitePress** (the Vue.js team's official successor) or **VuePress v2**. The entire VuePress v1 plugin ecosystem is inactive with no releases in 1-2+ years. If migration is not feasible short-term, at minimum bump `vuepress-plugin-check-md` to `0.0.3`.

---

## Summary of Recommended Actions

| Priority | Action | Effort |
|----------|--------|--------|
| **High** | Migrate `k8s.io/klog` v1 → `k8s.io/klog/v2` | Low — single import change + `go mod tidy` |
| **Medium** | Bump `vuepress-plugin-check-md` to 0.0.3 | Trivial |
| **Low** | Plan migration from VuePress v1 to VitePress | Medium — requires docs site rework |
| **Info** | Indirect deps (`gogo/protobuf`, `json-patch +incompatible`) will resolve with future Kubernetes lib bumps | No action needed now |
