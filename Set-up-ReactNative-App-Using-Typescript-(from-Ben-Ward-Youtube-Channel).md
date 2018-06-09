Use expo to create ReactNative App. 
`npm i -g exp`

error? - upgrade npm version (https://www.npmjs.com/package/npm-windows-upgrade) and run the above command again

`exp --version`   to make sure exp is installed

`exp init ts-app` to create the app

open the project in vs code using command `code ts-app` from command line. 

Add `"name" : "project name", "version" : "1.0.0" `fields to package.json file

Install react-native-typescript-transformer as dev dependency to transpile typescript into javascript 

`yarn add -D react-native-typescript-transformer typescript`
(if yarn is not already installed install it using chocolately. see Additional tools installed section)

add below options in app.json file
``` 
"packagerOpts":{
      "sourceExts":["ts", "tsx"],
      "transformer":"node_modules/react-native-typescript-transformer/index.js"
}
```

run command `move App.js App.tsx` (windows)

change `import React from 'react';` to `import * as React from 'react';` in `app.tsx` file

Initialize typescript by running command `npx tsc --init`

Open tsconfig.json and uncomment "jsx" option. Change its value from preserve to react-native

To start the project add below options to package.json file
```
"scripts": {
    "start": "exp start --offline",
    "ios": "exp ios"
  }
```
Now run `yarn start`

###### Additional tools installed 
**chocolately:**

install chocolately from cmd (run as admin)
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
**yarn:**

from cmd run
`choco install yarn`




