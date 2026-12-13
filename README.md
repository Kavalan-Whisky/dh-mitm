# Diffie-Hellman 中間人攻擊實驗室 (dh-mitm)

Educational/defensive security demo (zh-Hant UI, single-file, no dependencies).

- Real Diffie-Hellman math: modular exponentiation with BigInt, small teaching primes prominently labelled insecure.
- Alice / Bob / Eve diagram with MITM toggle: Eve establishes separate keys with each side, decrypts, optionally tampers, and relays messages (teaching XOR cipher, labelled insecure).
- Authentication toggle (signatures/certificates) that aborts the handshake and defeats MITM.
- Discrete-log brute-force meter showing why small primes are weak.

Open `index.html` in a browser. Educational only — never use these parameters for real communication.
