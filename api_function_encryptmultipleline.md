## `encryptMultipleLine(data, passphrase, times?)`

- **Type:** Function
- **In Version:** >= v1.3.0
- **Alias:**
  - `encryptML`
  - `encryptMultiLine`

### Description

```ts
encryptMultipleLine(data: string, passphrase: string, times: number = 1): string
```

Encrypt data.

### Argument

#### `data`

`<string>` Data that need to symmetric encrypt.

#### `passphrase`

`<string>` Passphrase that need to encrypt data; Must be at least 4 characters.

#### `times`

**\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.

### Return

`<string>` An encrypted data.

### Example

```js
symmetricCrypto.decryptMultipleLine("Hello, world!\nFoo.\nBar.", "githubnode");
/*=>
`LO1uspz3yPXlbDdi20Xk5kYPc06kZO3h0SH6mN+gCI/+xTRpeanWPNat17ufGpxE
NdLVDbUWDAeBK1MdXoO4rIbpBbwiCyaPU0ut8HOCCLXnidGM9EEbevuL8EGjQVSS
nh3fuCzHOXWhtBLHuIZyiz5n9/Om0uPZdHdEikei8ydjnpaVLaCT2p78Uamxc3m1`
*/
```
