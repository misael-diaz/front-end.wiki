Borrowing info from the stackoverflow [post](https://stackoverflow.com/questions/7580508/getting-chrome-to-accept-self-signed-localhost-certificate/31900210#31900210) that solved the issue for me

```
chrome://flags/#allow-insecure-localhost
```

then Enable temporarily unexpire flags that expired as of M118 and reload chromium 

try again

```
chrome://flags/#allow-insecure-localhost
```

and you should be able to see the option to Allow invalid certificates for resources loaded from localhost

