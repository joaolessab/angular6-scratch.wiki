- First I have made a proxy configuration on my package.json
```
  "scripts": {
    "start": "ng serve --proxy-config proxyconfig.json"}
```

- Then, I created this file:
```
{
    "/api": {
        "target": "http://localhost:4200",
        "secure": false,
        "changeOrigin": true
    }
}
```

- Create new 2 components, login and admin;