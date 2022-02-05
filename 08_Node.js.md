## Install Nodejs
[Download](https://nodejs.org/en/download/)

version:
```
node -v
```
## Install npm and project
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
## Install Packages
Install a package locally:
```
npm install PACKAGE_NAME@1.9.1
```
or
```
npm i PACKAGE_NAME
```
this will create a `package.json` file in the project folder.

Install a package globally:
```
npm install PACKAGE_NAME --g
```
Install packages from text file:
```
cat jsrequirements.txt | xargs npm install -g --save-dev --force
```
## Uninstall packages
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
Uninstall all global packages:
```
npm list -g --depth=0. | awk -F ' ' '{print $2}' | awk -F '@' '{print $1}'  | xargs npm remove -g
```
Using Powershell:
```
npm -gp ls --depth=0 | ForEach-Object { Get-Item $_ } | Where { $_.Name -ne 'npm' } | ForEach-Object { npm rm -g $_.Name }

```
remove `node_modules` folder:
```
find . -name "node_modules" -type d -exec rm -rf '{}' +
```
## List of packages
List installed packages:
```
npm list --g
```
or
```
npm -gp ls --depth=0
```
## Update packages
```
npm update
```
or
```
npm up
```
## Clean up
clean up old dependencies:
```
npm cache clean --force
```
## Test
run test (using whatever package you have installed, like jest):
```
npm t
```