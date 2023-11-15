# CRUXHash

## Table of contents

### Functions

- [getSeed](#getseed)
- [hash](#hash)
- [hashBigint](#hashbigint)
- [hashBoolean](#hashboolean)
- [hashBytes](#hashbytes)
- [hashEntries](#hashentries)
- [hashFunction](#hashfunction)
- [hashNumber](#hashnumber)
- [hashObject](#hashobject)
- [hashSequence](#hashsequence)
- [hashString](#hashstring)
- [hashSymbol](#hashsymbol)
- [hashValues](#hashvalues)

## Functions

### getSeed

▸ **getSeed**(`str`): `number`

Returns a new seed for the given string.

#### Parameters

| Name  | Type     | Description                 |
| :---- | :------- | :-------------------------- |
| `str` | `string` | a string to generate a seed |

#### Returns

`number`

an unsigned integer

---

### hash

▸ **hash**(`value`, `seed?`): `number`

Hashes an value into a unsigned int.

#### Parameters

| Name    | Type      | Default value | Description                   |
| :------ | :-------- | :------------ | :---------------------------- |
| `value` | `unknown` | `undefined`   | a value to be hashed          |
| `seed`  | `number`  | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashBigint

▸ **hashBigint**(`value`, `seed?`): `number`

Hashes a bigint into a unsigned int considering its string representation.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | `bigint` | `undefined`   | the bigint to be hashed       |
| `seed`  | `number` | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashBoolean

▸ **hashBoolean**(`value`, `seed?`): `number`

Hashes a boolean into a unsigned int.

#### Parameters

| Name    | Type      | Default value | Description                   |
| :------ | :-------- | :------------ | :---------------------------- |
| `value` | `boolean` | `undefined`   | the boolean to be hashed      |
| `seed`  | `number`  | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashBytes

▸ **hashBytes**(`value`, `seed?`): `number`

Hashes a buffer into a unsigned int.

#### Parameters

| Name    | Type              | Default value | Description                   |
| :------ | :---------------- | :------------ | :---------------------------- |
| `value` | `ArrayBufferLike` | `undefined`   | the buffer to be hashed       |
| `seed`  | `number`          | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashEntries

▸ **hashEntries**(`value`, `seed?`): `number`

Hashes an iterable into a unsigned int considering only the entries.

#### Parameters

| Name    | Type                                 | Default value | Description                   |
| :------ | :----------------------------------- | :------------ | :---------------------------- |
| `value` | `Iterable`\<[`unknown`, `unknown`]\> | `undefined`   | the iterable to be hashed     |
| `seed`  | `number`                             | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashFunction

▸ **hashFunction**(`value`, `seed?`): `number`

Hashes a function into a unsigned int considering its string representation.

#### Parameters

| Name    | Type       | Default value | Description                   |
| :------ | :--------- | :------------ | :---------------------------- |
| `value` | `Function` | `undefined`   | the function to be hashed     |
| `seed`  | `number`   | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashNumber

▸ **hashNumber**(`value`, `seed?`): `number`

Hashes an number into a unsigned int.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | `number` | `undefined`   | the number to be hashed       |
| `seed`  | `number` | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashObject

▸ **hashObject**(`value`, `seed?`): `number`

Hashes an object value into a unsigned int considering:

- If it is `null`, returns a fixed value.
- If it has a `hashCode`, returns `hash(value.hashCode(), seed)`;
- If it has an overwritten `valueOf`, returns `hash(value.valueOf(), seed)`;
- If it is an instance of `ArrayBuffer`, returns `hashBytes(value)`;
- If `ArrayBuffer.isView(value)` is true, returns `hashBytes(value.buffer)`;
- If it has a `Symbol.iterator` and:
  - is an instance of `Set`, returns `hashValues(value, seed)`;
  - is an instance of `Map`, returns `hashEntries(value, seed)`;
  - otherwise, returns `hashSequence(value, seed)`.
- Otherwise, returns `hashEntries(Object.entries(value))`.

To avoid collisions, this methods also considers the `value.constructor.name`
in the hashing, i.e., objects with equal properties but different
constructors can have a different hashes.

#### Parameters

| Name    | Type               | Default value | Description                   |
| :------ | :----------------- | :------------ | :---------------------------- |
| `value` | `null` \| `object` | `undefined`   | the object to be hashed       |
| `seed`  | `number`           | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashSequence

▸ **hashSequence**(`value`, `seed?`): `number`

Hashes an iterable into a unsigned int considering the value and the order
of the elements.

#### Parameters

| Name    | Type                    | Default value | Description                   |
| :------ | :---------------------- | :------------ | :---------------------------- |
| `value` | `Iterable`\<`unknown`\> | `undefined`   | the iterable to be hashed     |
| `seed`  | `number`                | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashString

▸ **hashString**(`value`, `seed?`): `number`

Hashes a string into a unsigned int considering its Unicode Normalization
NFD form.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | `string` | `undefined`   | the string to be hashed       |
| `seed`  | `number` | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashSymbol

▸ **hashSymbol**(`value`, `seed?`): `number`

Hashes a symbol into a unsigned int considering its string representation.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | `symbol` | `undefined`   | the symbol to be hashed       |
| `seed`  | `number` | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer

---

### hashValues

▸ **hashValues**(`value`, `seed?`): `number`

Hashes an iterable into a unsigned int considering only the elements.

#### Parameters

| Name    | Type                    | Default value | Description                   |
| :------ | :---------------------- | :------------ | :---------------------------- |
| `value` | `Iterable`\<`unknown`\> | `undefined`   | the iterable to be hashed     |
| `seed`  | `number`                | `0`           | a number to start the hashing |

#### Returns

`number`

an unsigned integer
