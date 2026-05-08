# Reproduction repository

This is to reproduce a false positive detected by Knip.

See <https://github.com/webpro-nl/knip/issues/1732>

## Reproduction steps

- Pull up developement environment with nix

  ```bash
  nix develop
  ```

- Install npm dependencies

  ```bash
  npm --prefix assets install
  ```

- Notice the deploy success

  ```bash
  npm --prefix assets run deploy
  ```

- Run Knip and notice `ts-node` is detected as unused devDependencies

  ```bash
  npm --prefix assets run knip
  ```

- Fix the issue with Knip

  ```bash
  npm --prefix assets run knip -- --fix
  npm --prefix assets install
  ```

- Notice the deploy failure

  ```bash
  npm --prefix assets run deploy
  ```

## Result

```bash
$ nix develop

$ nix# npm --prefix assets install

added 679 packages, and audited 682 packages in 18s

128 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

$ nix# npm --prefix assets run deploy

> deploy
> webpack --mode production

asset app.js 185 KiB [emitted] [minimized] (name: app) 1 related asset
modules by path ./node_modules/react-dom/ 533 KiB
  modules by path ./node_modules/react-dom/*.js 2.67 KiB
    ./node_modules/react-dom/client.js 1.34 KiB [built] [code generated]
    ./node_modules/react-dom/index.js 1.33 KiB [built] [code generated]
  modules by path ./node_modules/react-dom/cjs/*.js 530 KiB
    ./node_modules/react-dom/cjs/react-dom-client.production.js 523 KiB [built] [code generated]
    ./node_modules/react-dom/cjs/react-dom.production.js 6.5 KiB [built] [code generated]
modules by path ./node_modules/react/ 17 KiB
  ./node_modules/react/index.js 186 bytes [built] [code generated]
  ./node_modules/react/cjs/react.production.js 16.8 KiB [built] [code generated]
modules by path ./node_modules/scheduler/ 10.1 KiB
  ./node_modules/scheduler/index.js 194 bytes [built] [code generated]
  ./node_modules/scheduler/cjs/scheduler.production.js 9.94 KiB [built] [code generated]
./js/App.tsx 230 bytes [built] [code generated]
webpack 5.106.2 compiled successfully in 3509 ms

$ nix# npm --prefix assets run knip

> knip
> knip

Unused devDependencies (1)
ts-node  package.json:34:4

$ nix# npm --prefix assets run knip -- --fix

> knip
> knip --fix

Unused devDependencies (1)
ts-node  package.json:34:4  (removed)

$ nix# npm --prefix assets install

removed 14 packages, and audited 668 packages in 2s

128 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities

$ nix# npm --prefix assets run deploy

> deploy
> webpack --mode production

[webpack-cli] Unable load '/home/me/dev/myapp/assets/webpack.config.ts'
[webpack-cli] Unable to use specified module loaders for ".ts".
[webpack-cli] Cannot find module 'ts-node/register' from '/home/me/dev/myapp/assets'
[webpack-cli] Cannot find module 'sucrase/register/ts' from '/home/me/dev/myapp/assets'
[webpack-cli] Cannot find module '@babel/register' from '/home/me/dev/myapp/assets'
[webpack-cli] Cannot find module 'esbuild-register/dist/node' from '/home/me/dev/myapp/assets'
[webpack-cli] Cannot find module '@swc/register' from '/home/me/dev/myapp/assets'
[webpack-cli] Please install one of them
```
