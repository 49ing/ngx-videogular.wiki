1. Bump version in 
- package.json
- libs/ngx-videogular/package.json

2. Commit package.json file changes

3. Build and publish to npmjs.com

   Ensure you are running npm v14

```
npm run package
npm publish ./dist/libs/ngx-videogular 
```