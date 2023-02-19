## `SymmetricCryptor`

- **Type:** Class
- **In Version:** >= v1.3.0

### Description

```ts
SymmetricCryptor(passphrase: string): SymmetricCryptor;
SymmetricCryptor.decrypt(data: string, times: number = 1): string;
SymmetricCryptor.decryptMultipleLine(data: string, times: number = 1): string;
SymmetricCryptor.encrypt(data: string, times: number = 1): string;
SymmetricCryptor.encryptMultipleLine(data: string, times: number = 1): string;
```

A password based cryptor.

### Method

#### `@constructor`

- **`passphrase`:** `<string>` Passphrase that need to crypto data; Must be at least 4 characters.
- **Return:** `<SymmetricCryptor>`

#### `decrypt`

Decrypt data.

- **`data`:** `<string>` Data that need to symmetric decrypt.
- **`times`:** **\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.
- **Return:** `<string>` A decrypted data.

#### `decryptMultipleLine`

Decrypt data.

- **`data`:** `<string>` Data that need to symmetric decrypt.
- **`times`:** **\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.
- **Return:** `<string>` A decrypted data.

#### `encrypt`

Encrypt data.

- **`data`:** `<string>` Data that need to symmetric encrypt.
- **`times`:** **\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.
- **Return:** `<string>` An encrypted data.

#### `encryptMultipleLine`

Encrypt data.

- **`data`:** `<string>` Data that need to symmetric encrypt.
- **`times`:** **\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.
- **Return:** `<string>` An encrypted data.

### Example

```js
let Cryptor = new SymmetricCryptor("githubnode");
let data = "Hello, world!\nFoo.\nBar.";
let firstEncrypted = Cryptor.encrypt(data);
let secondEncrypted = Cryptor.encryptMultipleLine(data);
console.log(firstEncrypted);
// "TIdMOTTeor6q79ilfKkcInvWqQ/U4UUK5oXRSXxWhTbNpL88i/QDly9NFCt1d6JwkDWJ0nkLGKwsWbcA6tM2yg=="

console.log(secondEncrypted);
/*
`LO1uspz3yPXlbDdi20Xk5kYPc06kZO3h0SH6mN+gCI/+xTRpeanWPNat17ufGpxE
NdLVDbUWDAeBK1MdXoO4rIbpBbwiCyaPU0ut8HOCCLXnidGM9EEbevuL8EGjQVSS
nh3fuCzHOXWhtBLHuIZyiz5n9/Om0uPZdHdEikei8ydjnpaVLaCT2p78Uamxc3m1`
*/

let firstDecrypted = Cryptor.decrypt(firstEncrypted);
let secondDecrypted = Cryptor.decryptMultipleLine(secondEncrypted);
console.log(firstDecrypted);
// "Hello, world!\nFoo.\nBar."

console.log(secondDecrypted);
// "Hello, world!\nFoo.\nBar."
```
