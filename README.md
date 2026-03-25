# go-depu

[![Go Report Card](https://goreportcard.com/badge/github.com/dwaynebradley/go-depu)](https://goreportcard.com/report/github.com/dwaynebradley/go-depu)
[![Release](https://img.shields.io/github/v/release/dwaynebradley/go-depu.svg?style=flat-square)](https://github.com/dwaynebradley/go-depu)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Local dependency updates for Go

Forked from: https://github.com/kevwan/depu

Some advantages on keeping up-to-date:
- get more features
- known bugs or security issues get fixed
- not breaking for deprecated usages on must upgrade

And `go list` lists all the dependent packages for both direct and indirect usages, and `Indirect` fields always telling true. For details, check this issue: https://github.com/golang/go/issues/40364

## Installation

```shell
$ go install github.com/dwaynebradley/go-depu@latest
```

## How to use

In the directory of `go.mod`, run the following command:

```shell
$ go-depu
```

Results look like below if there are available updates:


Results looks like below if no updates:


