# Cli Apps
- [Cobra, Viper, Structs](https://github.com/benchkram/cli-utils/blob/main/base/cli/cmd_root.go)
- [Golang Ultimate Config for golang apps](https://benchkram.de/blog/dev/ultimate-config-for-golang-apps)
- [GoLang Cli with standard library](https://www.rapid7.com/blog/post/2016/08/04/build-a-simple-cli-tool-with-golang/)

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