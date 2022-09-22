## Getting Started

### Install

- **(v2.X.X)** NodeJS ^ v12.20.0 || ^ v14.15.0 || >= v16.13.0
- **(^ v1.5.0)**
  - NodeJS >= v12.13.0
  - NPM >= v6.12.0
- **(v1.3.X \~ v1.4.X)**
  - NodeJS >= v14.15.0
  - NPM >= v6.14.8

```sh
npm install @hugoalh/symmetric-crypto
```

### Use

#### CommonJS

**(v1.X.X)**

```js
const symmetricCrypto = require("@hugoalh/symmetric-crypto");
```

#### ModuleJS

```js
/* Either */
import * as symmetricCrypto from "@hugoalh/symmetric-crypto";// All
import symmetricCrypto from "@hugoalh/symmetric-crypto";// All (>= v1.3.1)
import { ... } from "@hugoalh/symmetric-crypto";// Part / Tree-shake
```
