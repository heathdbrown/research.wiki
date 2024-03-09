# Cli Apps
- [Cobra, Viper, Structs](https://github.com/benchkram/cli-utils/blob/main/base/cli/cmd_root.go)
- [Golang Ultimate Config for golang apps](https://benchkram.de/blog/dev/ultimate-config-for-golang-apps)
- [GoLang Cli with standard library](https://www.rapid7.com/blog/post/2016/08/04/build-a-simple-cli-tool-with-golang/)

```bash
go run main.go

go build main.go
```

```bash
mkdir <too>
go mod init github.com/<user>/<tool>
cobra-cli init
cobra-cli add <subcommand>
cobra-cli add <subcommand> -p <parentsubcommand>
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