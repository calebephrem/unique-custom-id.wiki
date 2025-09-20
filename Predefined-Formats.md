# 🧰 Predefined Formats

UCID comes with a rich set of predefined formats so you don’t have to memorize or manually configure every option. Whether you're mimicking UUIDs, generating short session tokens, or hashing-like IDs, UCID has you covered.

## ⚙️ What Are Predefined Formats?

Predefined formats are shortcut aliases for common ID styles. Internally, they map to specific configuration presets — so calling `ucid.format('uuid')` is equivalent to passing a full config object.

Example:

```js
ucid.format('uuid');
// Result: afe5791b-788a-0c72-dc61-34b008e3fd98
```

Under the hood, this is equivalent to:

```js
ucid({
  octets: 5,
  octetFormat: [8, 4, 4, 4, 12],
  includeOnly: '1234567890abcdef',
});
// Result: afe5791b-788a-0c72-dc61-34b008e3fd98
```

## 🧠 Format Aliases

Each format supports multiple aliases for convenience. For example, `'uuid'`, `'uuidv4'`, `'universal'`, and `'universal-id'` all point to the same configuration.

Here’s a list of supported formats and their aliases:

- `uuid`, `uuidv4`, `universal`, `universal-id`
- `nanoid`, `nano`, `nano-id`
- `ksuid`
- `cuid`
- `ulid`
- `snowflake`, `snowflake-id`
- `sha`, `sha1`
- `sha256`
- `sha512`
- `md5`
- `object`, `objectid`, `object-id`
- `mongo`, `objectid24`
- `objectid32`
- `digits`, `numeric`
- `alphanumeric`
- `alpha`
- `ts-id`, `timestamp-id`
- `epoch-id`
- `jwt-id`
- `bcrypt-id`
- `argon-id`
- `host-id`, `machine-id`
- `session-id`
- `short`, `mini`, `ghost`, `phantom`, `ninja`
- `shortuuid`, `short-uuid`, `short-uuidv4`
- `hex`, `hexadecimal`

## 🧪 Usage Examples

```js
ucid.format('uuid'); // uuidv4, universal or universal-id also works
// Result: 368463db-db52-768a-499b-88e1b6698036

ucid.format('sha');
// Result: b216a7459df37c38b701ac2b5ad1ad5c634260f2

ucid.format('nanoid');
// Result: G3diDfj4Y4dZtjFxke9Js

ucid.format('cuid');
// Result: c25u32ul06423krgbcuygdpce

ucid.format('shortuuid');
// Result: 9xk3zj1g

ucid.format('mongo');
// Result: 507f1f77bcf86cd799439011

ucid.format('ts-id');
// Result: 20250920-7zcqaoo0-t1mtis3v

ucid.format('hex');
// Result: 4f8c9a7e-9b2d4c1f-3a6e7d2b
```

## ✅ Remember

- Use predefined formats for consistency across environments.
- For hashing-like formats (`sha`, `md5`, etc.), remember these are **not** actual cryptographic hashes — just structural mimics.
