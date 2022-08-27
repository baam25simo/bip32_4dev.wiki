### [Standard conversion functions](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#conventions)
#### [point(p)](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L106)
[Cryptography lib](https://cryptography.io/en/latest/) is used for this implementation, specifically for point multiplication, in order to obtain the public key point from a seed. The used method is [`derive_private_key`](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ec/#cryptography.hazmat.primitives.asymmetric.ec.derive_private_key) with the following parameters:
- `private_value` - from mnemonic seed generation ([BIP-0039](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)) 
- `curve` - [SECP256K1](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/ec/#cryptography.hazmat.primitives.asymmetric.ec.SECP256K1) 

The returned object is an [`EllipticCurvePrivateKey`](https://github.com/pyca/cryptography/blob/2bb6785aef319802c9fc8e8678f889aaeaa1477d/src/cryptography/hazmat/backends/openssl/ec.py#L125) instance. We need to call the [`public_key`](https://github.com/pyca/cryptography/blob/2bb6785aef319802c9fc8e8678f889aaeaa1477d/src/cryptography/hazmat/backends/openssl/ec.py#L164)  method which return an [`EllipticCurvePublicKey`](https://github.com/pyca/cryptography/blob/2bb6785aef319802c9fc8e8678f889aaeaa1477d/src/cryptography/hazmat/backends/openssl/ec.py#L217) instance and the call [`public_numbers`](https://github.com/pyca/cryptography/blob/2bb6785aef319802c9fc8e8678f889aaeaa1477d/src/cryptography/hazmat/backends/openssl/ec.py#L236) which return an [`EllipticCurvePublicNumber`](https://github.com/pyca/cryptography/blob/2bb6785aef319802c9fc8e8678f889aaeaa1477d/src/cryptography/hazmat/primitives/asymmetric/ec.py#L347) instance. From it we need to call `x` and `y` properties in order to get the coordinates on elliptic curve.

#### [ser_32(i)](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L145)
Serialise a 32-bit unsigned integer i as a 4-byte sequence, most significant byte first.

#### [ser_256(i)](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L153)
Serialise the integer i as a 32-byte sequence, most significant byte first.

#### [ser_p(P)](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L161)
Serialise the coordinate pair P = (x, y) as a byte sequence using SEC's compressed form: (0x02 or 0x03 || ser256(x), where the header byte depends on the parity of the omitted y coordinate)

#### [parse_256(p)](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L168)
Interprets a 32-byte sequence as a 256-bit number, most significantant byte first.

### [Master key generation](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#master-key-generation)
We will define a [function](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L176) that derives a number of child keys from a parent key. In order to prevent these from depending solely on the key itself, we extend both private and public keys first with an extra 256 bits of entropy. This extension, called the **chain code**, is identical for corresponding private and public keys, and consists of 32 bytes.

- Generate a seed byte sequence S of choosen length (between 128 and 512 bits; 256 bits advised, eventually following the [BIP-0039](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) standard).
- Calculate I = HMAC-SHA512(key="Bitcoin seed", Data=S).
- Split I in tw0 32-byte sequences, I<sub>L</sub> and I<sub>R</sub> 
- Use parse256(I<sub>L</sub>) as master secret key and I<sub>R</sub> as master chain code
If parse256(I<sub>L</sub>) is 0 or greater equal than n, the master key is invalid.

### [Derivation path](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#the-key-tree)
We represent an extended private key as (k, c), with k the normal private key, and c the chain code. An extended public key is represented as (K, c), with K = point(k) and c the chain code.

Each extended key has [2<sup>31</sup>](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L20) normal child keys, and 2<sup>31</sup> hardened child keys. Each of these child keys has an index. The normal child keys use indices 0 through 2<sup>31</sup>-1. The hardened child keys use indices 2<sup>31</sup> through [2<sup>32</sup>](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L21)-1. To ease notation for hardened key indices, a number i<sub>H</sub> represents i+2<sup>31</sup>.

<img src="https://github.com/bitcoin/bips/blob/master/bip-0032/derivation.png?raw=true">

A derivation path such as `m/3H/2/5` can be decoded with a [function](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L65) that split the provided string and add at each hardened leaf 2<sup>31</sup>. Hardened leaf flag could be characters such as "H" or "h" or "'".

The function return a list with the leaf indexes.

### Child key derivation function (CKD)
Given a parent extended key and an index i, it is possible to compute the corresponding child extended key. The algorithm to do so depends on whether the child is a hardened key or not (or, equivalently, whether i ≥ 2<sup>31</sup>), and whether we're talking about private or public keys.

### [CKD_priv(k_parent, c_parent, i)](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#private-parent-key--private-child-key)
The function [CKDpriv](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L193)((k<sub>par</sub>, c<sub>par</sub>), i) -> (k<sub>i</sub>, c<sub>i</sub>) computes a child extended private key from the parent extended private key.

### [CKD_pub(K_parent, c_parent, i)](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#public-parent-key--public-child-key)
The function [CKDpub](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L211)((K<sub>par</sub>, c<sub>par</sub>), i) -> (K<sub>i</sub>, c<sub>i</sub>) computes a child extended public key from the parent extended public key. It is only defined for non-hardened child keys.

### [N(k, c)](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#private-parent-key--public-child-key)
The function [N](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L227)((k, c)) -> (K, c) computes the extended public key corresponding to an extended private key (the "neutered" version, as it removes the ability to sign transactions).

### [Key identifier](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#key-identifiers)
Extended keys can be identified by the [Hash160](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L172) (RIPEMD160 after SHA256) of the serialized ECDSA public key K, ignoring the chain code. The first 32 bits (4 bytes) of the identifier are called the key **fingerprint**.

### [Serialization of a derivation path leaf](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#serialization-format)
The extended private or public key can be [serialized](https://github.com/bitcoin/bips/blob/master/bip-0032.mediawiki#serialization-format) according specifics. The 78 byte structure can be encoded like other Bitcoin data in Base58, by first adding 32 [checksum bits](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L232) (derived from the double SHA-256 checksum), and then converting to the [Base58 representation](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L34). This results in a Base58-encoded string of up to 112 characters.

### [Compute derivation path leaf](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L84)
In order to compute the leaf of a generic derivation as m/3<sub>H</sub>/2/5 we need to compute CKDpriv(CKDpriv(CKDpriv(m,3<sub>H</sub>),2),5).

Equivalently for public keys, for a derivation path as m/3/2/5 we must compute CKDpub(CKDpub(CKDpub(M,3),2),5).



