# CRUXHash

## Table of contents

### Functions

- [getSeed](modules.md#getseed)
- [hash](modules.md#hash)
- [hashBoolean](modules.md#hashboolean)
- [hashFunction](modules.md#hashfunction)
- [hashIterable](modules.md#hashiterable)
- [hashIterableAsMap](modules.md#hashiterableasmap)
- [hashIterableAsSet](modules.md#hashiterableasset)
- [hashNumber](modules.md#hashnumber)
- [hashObject](modules.md#hashobject)
- [hashString](modules.md#hashstring)
- [hashSymbol](modules.md#hashsymbol)

## Functions

### getSeed

▸ `Const` **getSeed**(`str`: *string*): *number*

Returns a new seed for the given string.

#### Parameters

| Name  | Type     | Description                 |
| :---- | :------- | :-------------------------- |
| `str` | *string* | a string to generate a seed |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:322](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L322)

___

### hash

▸ `Const` **hash**(`value`: *unknown*, `seed?`: *number*): *number*

Hashes an value into a unsigned int. You can also pass a seed to initialize
the hashing. It handles most of trivial ECMAScript values and delegates for
a specialized hash function.

#### Parameters

| Name    | Type      | Default value | Description                   |
| :------ | :-------- | :------------ | :---------------------------- |
| `value` | *unknown* | -             | a value to be hashed          |
| `seed`  | *number*  | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:10](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L10)

___

### hashBoolean

▸ `Const` **hashBoolean**(`value`: *boolean*, `seed?`: *number*): *number*

Hashes a boolean into a unsigned int. Guarantees different results for the
`true` and `false`. You can also pass a seed to initialize the hashing.

#### Parameters

| Name    | Type      | Default value | Description                   |
| :------ | :-------- | :------------ | :---------------------------- |
| `value` | *boolean* | -             | the boolean to be hashed      |
| `seed`  | *number*  | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:39](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L39)

___

### hashFunction

▸ `Const` **hashFunction**(`value`: Function, `seed?`: *number*): *number*

Hashes a function into a unsigned int considering its string representation.
You can also pass a seed to initialize the hashing.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | Function | -             | the function to be hashed     |
| `seed`  | *number* | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:169](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L169)

___

### hashIterable

▸ `Const` **hashIterable**(`value`: *Iterable*<unknown\>, `seed?`: *number*): *number*

Hashes an iterable into a unsigned int considering its content. Based on
[Murmur3][Murmur3] hashing algorithm. You can also pass a seed to initialize
the hashing.

[Murmur3]: https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp

#### Parameters

| Name    | Type                 | Default value | Description                   |
| :------ | :------------------- | :------------ | :---------------------------- |
| `value` | *Iterable*<unknown\> | -             | the iterable to be hashed     |
| `seed`  | *number*             | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:231](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L231)

___

### hashIterableAsMap

▸ `Const` **hashIterableAsMap**(`value`: *Iterable*<[*unknown*, *unknown*]\>, `seed?`: *number*): *number*

Hashes an iterable into a unsigned int ignoring the order of the entries.
Based on [Murmur3][Murmur3] hashing algorithm. You can also pass a seed to
initialize the hashing.

[Murmur3]: https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp

#### Parameters

| Name    | Type                                | Default value | Description                       |
| :------ | :---------------------------------- | :------------ | :-------------------------------- |
| `value` | *Iterable*<[*unknown*, *unknown*]\> | -             | the entries iterable to be hashed |
| `seed`  | *number*                            | 0             | a number to start the hashing     |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:266](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L266)

___

### hashIterableAsSet

▸ `Const` **hashIterableAsSet**(`value`: *Iterable*<unknown\>, `seed?`: *number*): *number*

Hashes an iterable into a unsigned int ignoring the order of the elements.
Based on [Murmur3][Murmur3] hashing algorithm. You can also pass a seed to
initialize the hashing.

[Murmur3]: https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp

#### Parameters

| Name    | Type                 | Default value | Description                        |
| :------ | :------------------- | :------------ | :--------------------------------- |
| `value` | *Iterable*<unknown\> | -             | the elements iterable to be hashed |
| `seed`  | *number*             | 0             | a number to start the hashing      |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:247](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L247)

___

### hashNumber

▸ `Const` **hashNumber**(`value`: *number*, `seed?`: *number*): *number*

Hashes an arbitrary number into a unsigned int. Based on [Thomas Wang's
7-shift integer hash algorithm][Wang]. Provides support for `NaN`, `Infinity` and
`-Infinity`. You can also pass a seed to initialize the hashing.

[Wang]: http://burtleburtle.net/bob/hash/integer.html

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | *number* | -             | the number to be hashed       |
| `seed`  | *number* | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:58](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L58)

___

### hashObject

▸ `Const` **hashObject**(`value`: ``null`` \| *object*, `seed?`: *number*): *number*

Hashes an object value into a unsigned int considering:

- If it is `null`, returns a fixed value.
- If it has a `hashCode`, returns `hash(value.hashCode(), seed)`;
- If it has an overwritten `valueOf`, returns `hash(value.valueOf(), seed)`;
- If it has a `Symbol.iterator` and:
  - is an instance of `Set`, returns `hashIterableAsSet(value, seed)`
  - is an instance of `Map`, returns `hashIterableAsMap(value, seed)`
  - otherwise, returns `hashIterable(value, seed)`
- Otherwise, returns `hashIterableAsMap(Object.entries(value))`.

To avoid collisions, this methods also considers the `value.constructor.name`
in the hashing, i.e., objects with equal properties but different
constructors can have a different hashes.

#### Parameters

| Name    | Type                 | Default value | Description                   |
| :------ | :------------------- | :------------ | :---------------------------- |
| `value` | ``null`` \| *object* | -             | the object to be hashed       |
| `seed`  | *number*             | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:194](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L194)

___

### hashString

▸ `Const` **hashString**(`value`: *string*, `seed?`: *number*): *number*

Hashes a string into a unsigned int. Based on [Murmur3][Murmur3] hashing
algorithm. It performs an Unicode Normalization on the given string. You can
also pass a seed to initialize the hashing.

[Murmur3]: https://github.com/aappleby/smhasher/blob/master/src/MurmurHash3.cpp

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | *string* | -             | the string to be hashed       |
| `seed`  | *number* | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:99](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L99)

___

### hashSymbol

▸ `Const` **hashSymbol**(`value`: *symbol*, `seed?`: *number*): *number*

Hashes a symbol into a unsigned int considering its string representation.
You can also pass a seed to initialize the hashing.

#### Parameters

| Name    | Type     | Default value | Description                   |
| :------ | :------- | :------------ | :---------------------------- |
| `value` | *symbol* | -             | the symbol to be hashed       |
| `seed`  | *number* | 0             | a number to start the hashing |

**Returns:** *number*

an unsigned integer

Defined in: [index.ts:156](https://github.com/MaxRoecker/eshash/blob/5b96e91/index.ts#L156)
