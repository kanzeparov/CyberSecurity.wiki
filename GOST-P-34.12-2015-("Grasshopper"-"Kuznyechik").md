Kuznyechik (Russian: Кузнечик) is a symmetric block cipher. It has a block size of 128 bits and key length of 256 bits. It is defined in the National Standard of the Russian Federation GOST R 34.12-2015[3] and also in RFC 7801.

The name of the cipher can be translated from Russian as grasshopper, however, the standard explicitly says that the English name for the cipher is Kuznyechik. The designers claim that by naming the cipher Kuznyechik they follow the trend of difficult to pronounce algorithm names set up by Rijndael and Keccak.

The standard GOST R 34.12-2015 defines the new cipher in addition to the old GOST block cipher (now called Magma) one and does not declare the old cipher obsolete.

Kuznyechik is based on a substitution-permutation network, though the key schedule employs a Feistel network. The first block cipher with a mixed structure.

## Designations
![](https://cdn1.savepice.ru/uploads/2017/12/9/f711f3dac7af329a27eefd6f2b85d2d1-full.png)

## Description
For encryption, decryption and key generation, the following functions:
![](https://cdn1.savepice.ru/uploads/2017/12/9/d87a6730e0c3d9e4e9ccc548cd9e2c66-full.png)

## The nonlinear transformation

Non-linear transformation is given by substituting S = Bin8 S' Bin8−1.

Values of the substitution S' are given as array S' = (S'(0), S'(1), …, S'(255)):
![](https://cdn1.savepice.ru/uploads/2017/12/9/019483eeccec0d74eebedfc296e38b2c-full.png)

## Linear transformation
![](https://cdn1.savepice.ru/uploads/2017/12/9/a988a3cfe6c355f3039462705bd7912d-full.png)

operations of addition and multiplication are carried out in the field F.

## Key generation
![](https://cdn1.savepice.ru/uploads/2017/12/9/3920b34f39ff4ba09c403553bcbed673-full.png)

## Cryptanalysis
Riham AlTawy and Amr M. Youssef describe a meet-in-the-middle attack on the 5-round reduced Kuznyechik which allows to recover the key with time complexity of 2140, memory complexity of 2153, and data complexity of 2113.

Alex Biryukov, Leo Perrin, and Aleksei Udovenko published a paper in which they show that the S-Boxes of Kuznyechik and Streebog were not created pseudo-randomly but using a hidden algorithm which they were able to reverse engineer.

Later Leo Perrin and Aleksei Udovenko published two alternative decompositions of the S-Box and proved its connection to the S-Box of Belarusian cipher BelT. The authors of the paper note that while the reason of using such a structure remains unclear, generating S-Boxes by a hidden algorithm contradicts the concept of nothing up my sleeve numbers which could prove that no weaknesses were intentionally introduced in their design.

Riham AlTawy, Onur Duman, and Amr M. Youssef published two fault attacks on Kuznyechik which show the importance of protecting the implementations of the cipher.

# Reference implementation of GOST P 34.12 2015 (C code)
http://tc26.ru/standard/draft/PR_GOSTR-bch_v3.zip

## Implementation of GOST P 34.12 2015 (C++ code)
https://sourceforge.net/projects/cppcrypto/
