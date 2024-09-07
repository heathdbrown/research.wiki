# Hurl

## Windows Installation
- [Requires Visual C++ Redistributable Version](https://aka.ms/vs/17/release/vc_redist.x64.exe)
- Download and install Visual C++

```powershell
winget install hurl
```

## Cargo Install
```
cargo install hurl
```

## Basic command
```bash
hurl test.hurl 

hurl test.hurl —-test
```

## Hurl File

### Basic Example with 'test'
>This checks that there is a 200 returned
```bash
#test.hurl
GET http://httpbin.org
HTTP 200
```

### Authentication
>adds in authentication via HTTP headers
```bash
#test-auth.hurl
GET http://httpbing.org
```
 
# Resources
- [Hurl](https://hurl.dev/#whats-hurl)
