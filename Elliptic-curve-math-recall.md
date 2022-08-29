Elliptic curve used in Bitcoin, namely elliptic curve cryptography, uses the field and curve parameters defined by secp256k1.

### Point addition
In elliptic curve math, there is a point called the "point at infinity", which roughly corresponds to the role of zero in addition. On computers, it’s sometimes represented by x = y = 0 (which doesn’t satisfy the elliptic curve equation, but it’s an easy separate case that can be checked).
There is also a + operator, called "addition," which has some properties similar to the traditional addition of real numbers that gradeschool children learn.
Given two points P1 and P2 on the elliptic curve, there is a third point P3 = P1 + P2, also on the elliptic curve. Geometrically, this third point P3 is calculated by drawing a line between P1 and P2. This line will intersect the elliptic curve in exactly one additional place. Call this point P3' = (x, y). Then reflect in the x-axis to get P3 = (x, –y).
There are a couple of special cases that explain the need for the "point at infinity." If P1 and P2 are the same point, the line "between" P1 and P2 should extend to be the tangent on the curve at this point P1. This tangent will intersect the curve in exactly one new point. You can use techniques from
calculus to determine the slope of the tangent line. These techniques curiously work, even though we are restricting our interest to points on the curve with two integer coordinates!
In some cases (i.e., if P1 and P2 have the same x values but different y values), the line between P1 and P2 will be exactly vertical, in which case P3 = "point at infinity." If P1 is the "point at infinity," then P1 + P2 = P2. Similarly, if P2 is the point at infinity, then P1 + P2 = P1. This shows how the point at infinity plays the role of zero.
It turns out that + is associative, which means that (A + B) + C = A + (B + C). That means we can  rite A + B + C without parentheses and without ambiguity.

Elliptic curve used in Bitcoin protocol is SECP256K1, which is defined as

y<sup>2</sup> = x<sup>3</sup> + 7 (mod p)

(mod p) operation in python is performed with `%` operator.

Since the the line between P1 and P2 is required, the slope should be computed. Deriving the function the following is obtained:

2y y' = 3x<sup>2</sup> (mod p) -> y' = 3x<sup>2</sup> / 2y (mod p) -> y' = 3x<sup>2</sup> (2y)<sup>-1</sup> (mod p)

Using [modular multiplicative inverse](https://en.m.wikipedia.org/wiki/Modular_multiplicative_inverse) of the [modular arithmetic](https://en.m.wikipedia.org/wiki/Modular_arithmetic) which states

a<sup>-1</sup> = a<sup>m-2</sup> (mod m)

the above equation can be rewritten as

y' = 3x<sup>2</sup> {(2y)<sup>p-2</sup> (mod p)} (mod p) -> y' = 3x<sup>2</sup> {(2y)<sup>p-2</sup> (mod p)} (mod p)

So if P1 != P2 then

<img src="https://latex.codecogs.com/svg.image?\large&space;\bg{white}m&space;=&space;\frac{y(P1)&space;-&space;y(P2)}{x(P1)&space;-&space;x(P2)}&space;(mod&space;p)"/>

else 

<img src="https://latex.codecogs.com/svg.image?m&space;=&space;3x^{2}&space;[(2y)^{p-2}&space;(mod&space;p)]&space;(mod&space;p)"/>

##### [Get y knowing x](https://github.com/baam25simo/bip32_4dev/blob/1282453de858d7567e7db2882e50e8da2b6a5ed4/bip32/bip32.py#L114)

In order to calculate `y` knowing `x` we need to start from 

y = (x<sup>3</sup> + 7 (mod p))<sup>1/2</sup> (mod p) -> y = (y<sup>2</sup>)<sup>1/2</sup> (mod p)

According to [quadratic residue](https://en.m.wikipedia.org/wiki/Quadratic_residue) 
a<sup>(p-1)/2</sup> = 1 (mod p) -> a * a<sup>(p-1)/2</sup> = 1 * a (mod p) -> a<sup>(p+1)/2</sup> = a (mod p)

and then 
((y<sup>2</sup>)<sup>1/2</sup>)<sup>(p+1)/2</sup> = y (mod p) -> (y<sup>2</sup>)<sup>(p+1)/4</sup> = y (mod p) -> y = (y<sup>2</sup>)<sup>(p+1)/4</sup> (mod p)

A possible implementation could be [this](https://github.com/bitcoin/bips/blob/52f68fecd8ec9604672e26392468e7e7edf25a5e/bip-0340/reference.py#L71).

### Point multiplication 
In elliptic curve arithmetic multiplicating a point n-times means adding the same point to itself n-times.

The number must be contained in a 256 bits.
Basic implementation could be the [this](https://github.com/bitcoin/bips/blob/52f68fecd8ec9604672e26392468e7e7edf25a5e/bip-0340/reference.py#L54).