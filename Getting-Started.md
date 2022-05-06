# Getting Started
First, install the package with NPM
```
npm install openlogger-node
```
## Making a logger
```js
import openlogger from 'openlogger-node'
import chalk from 'chalk'
const log = new openlogger('Test', chalk.green, { // you can just make color null if you want it to be white
    format: '[%n/%t]: %i', // You can change this if you want, or remove it for the default value
    debugLevel: 0,
})
```
## output something
```js
log.info("Hello world")
```
Expected output:
```
[Test/INFO]: hello world
```
## Format variables
- %n - Name of the logger
- %t - Logger type (info, warn, error, fatal, debug)
- %i - The input given