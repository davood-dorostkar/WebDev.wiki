## Install Nodejs
[Download](https://nodejs.org/en/download/)

version:
```
node -v
```
## npm commands
npm is the default package manager; [Documentation](https://docs.npmjs.com/cli/v6/commands), [Usefull guide](https://www.sitepoint.com/npm-guide/)

install:

[install guide](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
```
npm install -g npm
```
version:
```
npm -v
```
start a project:
```
npm init
```
Install a package locally:
```
npm install PACKAGE_NAME@1.9.1
```
or
```
npm i PACKAGE_NAME
```
this will create a `package.json` file in the project folder.

samplae `package.json`:
```
{
  "name": "project",
  "version": "1.0.0",
  "lockfileVersion": 1,
  "requires": true,
  "dependencies": {
    "underscore": {
      "version": "1.9.1",
      "resolved": "https://registry.npmjs.org/underscore/-/underscore-1.9.1.tgz",
      "integrity": "sha512-5/4etnCkd9c8gwgowi5/om/mYO5ajCaOgdzj/oW+0eQV9WxKBDZw5+ycmKmeaTXjInS/W0BzpGLo2xR2aBwZdg=="
    }
  }
}
```
Remove a package locally:
```
npm uninstall PACKAGE_NAME 
```
or
```
npm un PACKAGE_NAME
```
To also remove references and devDependencies in `package.json`:
```
npm uninstall -S <package-name>
npm uninstall -D <package-name>
```
Install a package globally:
```
npm install PACKAGE_NAME --g
```
Install packages from text file:
```
cat jsrequirements.txt | xargs npm install -g --save-dev --force
```
List installed packages:
```
npm list --g
```
or
```
npm -gp ls --depth=0
```
Uninstall all global packages:
```
npm list -g --depth=0. | awk -F ' ' '{print $2}' | awk -F '@' '{print $1}'  | xargs npm remove -g
```
Using Powershell:
```
npm -gp ls --depth=0 | ForEach-Object { Get-Item $_ } | Where { $_.Name -ne 'npm' } | ForEach-Object { npm rm -g $_.Name }

```
update packages:
```
npm update
```
or
```
npm up
```
clean up old dependencies:
```
npm cache clean --force
```
remove `node_modules` folder:
```
find . -name "node_modules" -type d -exec rm -rf '{}' +
```
run test (using whatever package you have installed, like jest):
```
npm t
```