エラーメッセージにmetroを入れろと言われたので、
`npm install metro`
を実行。

次は、↓のエラーでexpoが起動しない。

```
Cannot find module 'react-native/package.json'
Require stack:
```

```
yyosuke@MacBook-Pro:~/workspace/first-news-app (master *)$ expo start
Starting project at /Users/yyosuke/workspace/first-news-app
Expo DevTools is running at http://localhost:19002
Opening DevTools in the browser... (press shift-d to disable)
Cannot find module 'react-native/package.json'
Require stack:
- /Users/yyosuke/workspace/first-news-app/noop.js
Error: Cannot find module 'react-native/package.json'
Require stack:
- /Users/yyosuke/workspace/first-news-app/noop.js
    at Function.Module._resolveFilename (internal/modules/cjs/loader.js:957:15)
    at resolveFileName (/usr/local/lib/node_modules/expo-cli/node_modules/resolve-from/index.js:29:39)
    at resolveFrom (/usr/local/lib/node_modules/expo-cli/node_modules/resolve-from/index.js:43:9)
    at Object.module.exports [as default] (/usr/local/lib/node_modules/expo-cli/node_modules/resolve-from/index.js:46:47)
    at Object.resolveModule (/usr/local/lib/node_modules/expo-cli/node_modules/@expo/config/src/Modules.ts:14:21)
    at getDefaultConfig (/usr/local/lib/node_modules/expo-cli/node_modules/@expo/metro-config/src/ExpoMetroConfig.ts:39:5)
    at Object.loadAsync (/usr/local/lib/node_modules/expo-cli/node_modules/@expo/metro-config/src/ExpoMetroConfig.ts:106:23)
    at runMetroDevServerAsync (/usr/local/lib/node_modules/expo-cli/node_modules/@expo/dev-server/src/MetroDevServer.ts:40:45)
    at startDevServerAsync (/@expo/xdl@59.0.11/src/Project.ts:1747:32)
```
https://stackoverflow.com/questions/43221436/react-native-init-error-cannot-find-module-node-modules-react-native-package-j
によると、node_modulesを再インストールする必要があるらしい。

`sudo rm -rf node_modules && npm install`を試したらいけるようになった。
