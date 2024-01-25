# Stream Cipher Algorithms
1. XChaCha20
2. XSalsa20
3. AES256GCM
4. SM4-CTR

The security ranking of these algorithms is both subjective and objective.\
XChaCha20->XSalsa20->AES256GCM->SM4-CTR

1st and 2nd option will always be considered as secure because they're originally stream cipher and there're not a whole lot of serious security vulnerabilities that can be applicable to them. As an extra consideration, they can be supported and run on most devices, it's also constant time.

3rd option can only be considered secure if your hardware allows for hardware accelerated version of AES256GCM implementation. However, if your hardware doesn't support this implementation which falls back to normal implementation, this version of AES256GCM may have vulnerabilities such as side channel attacks. 

4th option is using SM4 in counter mode. However, I am not an expert cryptography engineer/developer, my implementation of such stream cipher may consider not that acceptable in security stringent environment.

# MAC algorithms
1. HMAC-SHA512
2. Keyed-Blake2B
3. Poly1305
4. KMAC
5. Keccak(MACKey|Message)
6. SHAKE(MACKey|Message)
7. HMAC-SM3

## Long term and secure storing of encrypted data
If your primary concern is long term and secure storage of encrypted data, Poly1305 is completely out. This has something to with the output size of Poly1305. It has only 128 bits or 16 bytes. It may not have a strong collision resistance. 

Your safest bet will most likely be HMAC-SHA512. However, it may be slow compare to modern algorithms.

## Long term storing of encrypted data
Poly1305 is again out. Your alternative option will be ranked with the following.\
Keyed-Blake2B->KMAC->HMAC-SM3->Keccak->SHAKE

## Other notes
It's best to consult expert cryptographers to know what MAC algorithms to choose. Not all algorithms will be here to stay if there's future updates.