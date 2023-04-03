## `SymmetricCryptor`

- **Type:** Class
- **In Version:** >= v1.3.0

### Description

```ts
new SymmetricCryptor(passphrase: string): SymmetricCryptor;
  .decrypt(data: string, times: number = 1): string;
  .decryptMultipleLine(data: string, times: number = 1): string;
  .encrypt(data: string, times: number = 1): string;
  .encryptMultipleLine(data: string, times: number = 1): string;

SymmetricCryptor.decrypt(data: string, passphrase: string, times: number = 1): string;
SymmetricCryptor.decryptMultipleLine(data: string, passphrase: string, times: number = 1): string;
SymmetricCryptor.encrypt(data: string, passphrase: string, times: number = 1): string;
SymmetricCryptor.encryptMultipleLine(data: string, passphrase: string, times: number = 1): string;
```

A password based cryptor.

### Argument

#### `data`

`<string>` Data that need to symmetric decrypt.

#### `passphrase`

`<string>` Passphrase that need to crypto data; Must be at least 4 characters.

#### `times`

**\[Optional\]** `<number = 1>` Crypto rotation; Must be a number (integer, positive and safe) and > 0.

### Return

- **`decrypt`:** `<string>` A decrypted data.
- **`decryptMultipleLine`:** `<string>` A decrypted data.
- **`encrypt`:** `<string>` An encrypted data.
- **`encryptMultipleLine`:** `<string>` An encrypted data.

### Example

```js
let cryptor = new SymmetricCryptor("githubnode");
let data = "Hello, world!\nFoo.\nBar.";
let firstEncrypted = cryptor.encrypt(data);
let secondEncrypted = cryptor.encryptMultipleLine(data);
console.log(firstEncrypted);
// "TIdMOTTeor6q79ilfKkcInvWqQ/U4UUK5oXRSXxWhTbNpL88i/QDly9NFCt1d6JwkDWJ0nkLGKwsWbcA6tM2yg=="

console.log(secondEncrypted);
/*
`LO1uspz3yPXlbDdi20Xk5kYPc06kZO3h0SH6mN+gCI/+xTRpeanWPNat17ufGpxE
NdLVDbUWDAeBK1MdXoO4rIbpBbwiCyaPU0ut8HOCCLXnidGM9EEbevuL8EGjQVSS
nh3fuCzHOXWhtBLHuIZyiz5n9/Om0uPZdHdEikei8ydjnpaVLaCT2p78Uamxc3m1`
*/

let firstDecrypted = cryptor.decrypt(firstEncrypted);
let secondDecrypted = cryptor.decryptMultipleLine(secondEncrypted);
console.log(firstDecrypted);
// "Hello, world!\nFoo.\nBar."

console.log(secondDecrypted);
// "Hello, world!\nFoo.\nBar."
```
