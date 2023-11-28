- gau to pull urls
```shell
echo "domain.com" | gau --blacklist --blacklist jpg,jpeg,gif,css,tif,tiff,png,ttf,woff,woff2,ico,pdf,svg,txt,js | grep '=' | qsreplace -a | anew gau-urls.txt
```
- Use ffuf to check for urls
```shell
ffuf -u 'FUZZ' -w gau-urls.txt -rate 100
```

# Resources
- https://github.com/nahamsec/Resources-for-Beginner-Bug-Bounty-Hunters
- https://github.com/KingOfBugbounty/KingOfBugBountyTips
- https://github.com/tomnomnom
- https://github.com/projectdiscovery