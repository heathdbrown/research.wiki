# Cli Apps
- [Cobra, Viper, Structs](https://github.com/benchkram/cli-utils/blob/main/base/cli/cmd_root.go)
- [Golang Ultimate Config for golang apps](https://benchkram.de/blog/dev/ultimate-config-for-golang-apps)
- [GoLang Cli with standard library](https://www.rapid7.com/blog/post/2016/08/04/build-a-simple-cli-tool-with-golang/)
- [CharmBracelet libraries for pretty TUI/cli apps](https://github.com/charmbracelet)
- [GoLang CLI Apps](https://github.com/heathdbrown/research/issues/76)

```bash
go run main.go

go build main.go
```

## Cobra basics
```bash
mkdir <too>
go mod init github.com/<user>/<tool>
cobra-cli init
cobra-cli add <subcommand>
cobra-cli add <subcommand> -p <parentsubcommand>
```

## CLI with Standard library

- From Rapid7

```go
package main

import (
	"flag"
	"fmt"
	"os"
)

func main() {
	fmt.Println("packat summary")
	textPtr := flag.String("text", "", "Text to parse.")
	metricPtr := flag.String("metric", "chars", "Metric {chars|words|lines};.")
	uniquePtr := flag.Bool("unique", false, "Measure unique values of a metric.")
	flag.Parse()

	if *textPtr == "" {
		flag.PrintDefaults()
		os.Exit(1)
	}

	fmt.Printf("textPtr: %s, metricPtr: %s, uniquePtr: %t\n", *textPtr, *metricPtr, *uniquePtr)
}
```

Example output from Go code:

```bash
go run main.go -text "test"
packat summary
textPtr: test, metricPtr: chars, uniquePtr: false
```

# Tools
- [Json to Go Structs](https://mholt.github.io/json-to-go/)

```go
	var u User = User{
		Name:                 "Bob",
		Email:                "bob@testemail.local",
		LoginAccountGroup:    LoginAccountGroup{Aid: 12345},
		AccountGroupRoles:    []AccountGroupRoles{AccountGroupRoles{
			AccountGroup: AccountGroup{
				Aid: 0,
			},
			Roles:        []Roles{Roles{
				RoleID: 0,
			}},
		}},
		AllAccountGroupRoles: []AllAccountGroupRoles{AllAccountGroupRoles{
			RoleID: 0,
		}},
	}
```

# References
- https://gobyexample.com/
- https://go.dev/doc/devel/release
- https://snyk.io/advisor/packages/golang/popular
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests)
- [GoLang CLI API Wrapper](http://blog.hellonico.info/posts/golang/jquants/#using-the-library-from-an-external-program)
- [Github Style Guide for CLI apps](https://primer.style/guides/introduction)
- [Learning Go Book (code repos)](https://github.com/learning-go-book-2e/ch03)
- [GoLang Best Practices](https://medium.com/@golangda/golang-quick-reference-top-20-best-coding-practices-c0cea6a43f20)
- [Youtube Cobra Example from SkunkWorks](https://github.com/cloud-native-skunkworks/toolbox-cli-example/blob/main/cmd/net/ping.go)
- [Youtube Blueprint example](https://github.com/Melkeydev/go-blueprint/tree/main)
- [Go Articles](https://go.dev/doc/articles/wiki/)
- [Gophercises](https://gophercises.com/)
- [Gophercises Github](https://github.com/gophercises)
- [Grafana Web Services Overview](https://grafana.com/blog/2024/02/09/how-i-write-http-services-in-go-after-13-years/)
- [Awesome Go list of Go libraries](https://github.com/avelino/awesome-go)