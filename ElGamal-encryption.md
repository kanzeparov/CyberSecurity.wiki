## ElGamal<a id="orgheadline8"></a>

Security of the ElGamal algorithm depends on the difficulty of computing discrete logs
in a large prime modulus

### Key generation<a id="orgheadline5"></a>

1.  Choose a random prime integer *p* as *p* = 2 *p*' + 1 with *p*' is prime
2.  Choose a random integer in (Z/<sub>p</sub>Z)<sup>\*</sup> of order *p*'
3.  Choose a random integer *x* in [0, *p*' - 1]
4.  Compute *h* = g<sup>x</sup> in Z/<sub>p</sub>Z

<table border="2" cellspacing="0" cellpadding="6" rules="groups" frame="hsides">


<colgroup>
<col  class="org-left" />

<col  class="org-left" />
</colgroup>
<thead>
<tr>
<th scope="col" class="org-left">public key</th>
<th scope="col" class="org-left">secret key</th>
</tr>
</thead>

<tbody>
<tr>
<td class="org-left">(p, g, h)</td>
<td class="org-left">(p, x)</td>
</tr>
</tbody>
</table>

### Encryption<a id="orgheadline6"></a>

1.  Choose a random *r* in [1, *p*' - 1]
2.  The encrypted message is (g<sup>r</sup>, m\*h<sup>r</sup>)

ElGamal encryption is probabilistic, meaning that a single plaintext can be encrypted
to many possible ciphertexts (but ElGamal encryption produces a 2:1 expansion in size from plaintext to ciphertext).

### Decryption<a id="orgheadline7"></a>

-   Entry : (g<sup>r</sup>, m\*h<sup>r</sup>)
    -   h = g<sup>x</sup> <sup><a id="fnr.1" class="footref" href="#fn.1">1</a></sup>
    -   (g<sup>r</sup>)<sup>x</sup> = (g<sup>x</sup>)<sup>r</sup> = h<sup>r</sup>
    -   message = m\*h<sup>r</sup>/h<sup>r</sup>

<div id="footnotes">
<h2 class="footnotes">Footnotes: </h2>
<div id="text-footnotes">

<div class="footdef"><sup><a id="fn.1" class="footnum" href="#fnr.1">1</a></sup> <div class="footpara">Cf. 4. of Key generation</div></div>


</div>
</div>
