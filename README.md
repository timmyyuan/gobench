# GoBench

**A Benchmark Suite of Real-World Go Concurrency Bugs (CGO 2021)**

GoBench was introduced at CGO 2021 as a benchmark suite for Go concurrency bugs. The original suite consists of two complementary collections:

- **GoReal:** 82 real-world concurrency bugs from 9 popular open-source applications.
- **GoKer:** 103 bug kernels extracted and simplified from 67 of the GoReal bugs and 36 additional bugs reported in prior research, with the aim of preserving their bug-inducing complexities.

These bugs cover both traditional and Go-specific concurrency issues. GoBench is designed to support the study of Go concurrency bugs and the evaluation of bug detection and testing tools.

- [Original paper (CGO 2021)](https://doi.org/10.1109/CGO51591.2021.9370317)
- [Detailed benchmark documentation](./gobench/README.md)

## Research and Industrial Adoption

Since its publication at CGO 2021, GoBench has been used to evaluate concurrency testing, program verification, and runtime bug detection techniques. The following are selected examples of its use.

### Adoption in the Official Go Runtime

The Go project has adapted examples from GoKer and incorporated them into its runtime test suite for goroutine leak profiling. This feature was introduced experimentally in Go 1.26 and became generally available in Go 1.27.

- [GoKer test cases in the official Go repository](https://go.googlesource.com/go/+/master/src/runtime/testdata/testgoroutineleakprofile/goker/)
- [GoKer README and attribution](https://go.googlesource.com/go/+/master/src/runtime/testdata/testgoroutineleakprofile/goker/README.md)
- [Runtime test implementation](https://go.dev/src/runtime/goroutineleakprofile_test.go)
- [Go 1.27 release notes](https://go.dev/doc/go1.27#goroutine-leak-profile) and [Go blog: Goroutine Leak Profiles](https://go.dev/blog/goroutine-leak-profiles)

### Selected Research Using GoBench

| Venue | Research | Use of GoBench |
| --- | --- | --- |
| POPL 2026 | [The Complexity of Testing Message-Passing Concurrency](https://doi.org/10.1145/3776643) | Uses six GoReal projects to evaluate channel consistency checking algorithms (Section 5.2). |
| ASPLOS 2025 | [Dynamic Partial Deadlock Detection and Recovery via Garbage Collection](https://doi.org/10.1145/3676641.3715990) (Golf) | Includes microbenchmarks derived from GoBench to evaluate GC-based partial deadlock detection (Section 6.1 and Appendix A.2.4). |
| ESEM 2025 | [Go-Oracle: Automated Test Oracle for Go Concurrency Bugs](https://doi.org/10.1109/ESEM64174.2025.00048) | Uses eight GoBench subject programs to evaluate a learning-based test oracle. |
| ASE 2023 | [Effective Concurrency Testing for Go via Directional Primitive-Constrained Interleaving Exploration](https://doi.org/10.1109/ASE56229.2023.00086) (GoPie) | Uses 68 blocking bug kernels from GoKer to evaluate concurrency testing techniques. |

If you use GoBench in your research or tools, please consider opening an issue or submitting a pull request to help keep this list up to date.

## Artifact evaluation in our CGO 2021 paper

To reproduce the original artifact evaluation, run:

```sh
make all
```

Results can be found in [artifact.pdf].

[artifact.pdf]:artifact.pdf

## Prequisites

* OS: `Linux`, `MacOS`

* Software: `go 1.13+` and `rsync`

## Call GoBench in Go

The following example demonstrates the GoBench harness API.

```go
package main

import (
	"fmt"
	"github.com/timmyyuan/gobench"
	"path/filepath"
	"strings"
	"time"
)

func main() {
	s := gobench.NewSuite(gobench.SuiteConfig{
		ExecEnvConfig: gobench.ExecEnvConfig{
			Count:   1,
			Timeout: 5 * time.Second,
			Repeat:  2,
			PositiveCheckFunc: func(r *gobench.SingleRunResult) bool {
				return strings.Contains(string(r.Logs), "DATA RACE")
			},
		},
		Name:   "go-rd",
		Type:   gobench.GoKerNonBlocking,
		BugIDs: []string{"etcd_4876"},
		SetUpFunc: func() {
			// You can do some changes for etcd_4876 here before start the suite.
		},
	})

	s.Run()

	result := s.GetResult("etcd_4876")
	fmt.Printf("etcd_4876 logs -> %s\n", filepath.Join(result.OutputDir, "full.log"))

	if result.IsPositive() {
		fmt.Println("OK, we reproduced etcd_4876 in GoBench (GoKer)")
	} else {
		fmt.Println("Sorry, we failed to reproduce etcd_4876 in GoBench (GoKer)")
	}
}
```

You can find this example in `gobench/examples`. Run it by:

```
go run gobench/examples/goker/main.go
```

## Citation

If you use GoBench in your research, please cite the original paper:

Ting Yuan, Guangwei Li, Jie Lu, Chen Liu, Lian Li, and Jingling Xue. GoBench: A Benchmark Suite of Real-World Go Concurrency Bugs. In *2021 IEEE/ACM International Symposium on Code Generation and Optimization (CGO)*, pp. 187–199, 2021. [DOI: 10.1109/CGO51591.2021.9370317](https://doi.org/10.1109/CGO51591.2021.9370317).

```bibtex
@inproceedings{yuan2021gobench,
  author    = {Yuan, Ting and Li, Guangwei and Lu, Jie and Liu, Chen and Li, Lian and Xue, Jingling},
  title     = {{GoBench}: A Benchmark Suite of Real-World {Go} Concurrency Bugs},
  booktitle = {2021 IEEE/ACM International Symposium on Code Generation and Optimization (CGO)},
  year      = {2021},
  pages     = {187--199},
  doi       = {10.1109/CGO51591.2021.9370317}
}
```
