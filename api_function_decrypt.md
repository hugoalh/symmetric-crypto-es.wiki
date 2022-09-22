## `decrypt(data, passphrase, times?)`

- **Type:** Function
- **In Version:** >= v1.3.0

### Description

```ts
decrypt(data: string, passphrase: string, times: number = 1): string
```

Decrypt data.

### Argument

#### `data`

`<string>` Data that need to symmetric decrypt.

#### `passphrase`

`<string>` Passphrase that need to decrypt data; Must be at least 4 characters.

#### `times`

**\[Optional\]** `<number = 1>` Crypto rotation; Must be a number which finite, integer, positive, safe, and greater than 0.

### Return

`<string>` A decrypted data.

### Example

```js
symmetricCrypto.decrypt("TIdMOTTeor6q79ilfKkcInvWqQ/U4UUK5oXRSXxWhTbNpL88i/QDly9NFCt1d6JwkDWJ0nkLGKwsWbcA6tM2yg==", "githubnode");
//=> "Hello, world!\nFoo.\nBar."
```
