
- Using ping with `&&` and `||` for an action afterwards based on positive or negative.

```bash
ping 1.1.1.1 -c 3 && echo "It's UP" || echo "It's Down"
```