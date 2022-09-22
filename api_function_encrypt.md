## `encrypt(data, passphrase, times?)`

- **Type:** Function
- **In Version:** >= v1.3.0

### Description

```ts
encrypt(data: string, passphrase: string, times: number = 1): string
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
symmetricCrypto.encrypt("Hello, world!\nFoo.\nBar.", "githubnode");
//=> "TIdMOTTeor6q79ilfKkcInvWqQ/U4UUK5oXRSXxWhTbNpL88i/QDly9NFCt1d6JwkDWJ0nkLGKwsWbcA6tM2yg=="
```
