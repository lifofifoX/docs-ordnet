---
title: Auction Wallets
description: Reconstruct a mainnet auction wallet’s Taproot scripts and deposit address from public keys.
sidebar:
  order: 5
---

You and ORD.NET can spend a deposit together (2-of-2). You can spend it unilaterally 12,960 blocks after it confirms. To reconstruct the deposit address without an auction wallet backup, start with the ordinals account you used at setup.

## Find your public keys

Set the shell variables `user_key` and `recovery_key` using the row for your wallet.

| Original ordinals wallet | `user_key` | `recovery_key` |
| --- | --- | --- |
| Xverse or UniSat software, Taproot (`bc1p…`) | The 32-byte `witness_program` from `bitcoin-cli validateaddress <ordinals-address>`. This key already includes the Taproot tweak. | Same as `user_key` |
| UniSat software, native SegWit (P2WPKH) | Export the compressed public key for your ordinals address and remove its `02` or `03` prefix. The address alone contains only a hash. | Same as `user_key` |
| Xverse with Ledger | Append `/0/0` to your Ledger account xpub at `m/86'/0'/n'`. Choose the account whose first BIP86 receive address matches your ordinals address. | Append `/2/0` to the same account xpub |

## Reconstruct the deposit address

Run this with Bitcoin Core on mainnet and `jq`. Compare the result with the address on your original deposit.

```sh
internal_key=2b9cefda4c09537a20a8c0208983f1547b9202cd0149b687ba741e0d9972fb47
cosigner_key=97a3c0297696b1dd2f40262b975024f866a5b41aeb5babaa25d247001f685e0a
descriptor="tr($internal_key,{multi_a(2,$user_key,$cosigner_key),and_v(v:older(12960),pk($recovery_key))})"
bitcoin-cli deriveaddresses "$(bitcoin-cli getdescriptorinfo "$descriptor" | jq -r .descriptor)"
```

ORD.NET’s mainnet auction cosigner uses this account xpub. Its `/0/0` child, encoded as an x-only public key, is `cosigner_key` above.

```text
[a3db2583/86'/0'/0']xpub6Bgik7q2aBkDVu7Y7oUGej2NLxknN5XACAdsL2Mzz7uPSWQoKnZuDf1vjcuhTz8ugRFxpUEVTxmG8E4cKfc1y5HTiprZKNUPKwraJtgnBEy
```

The descriptor commits to two tapscript leaves (version `0xc0`). Each key below is a 32-byte x-only public key.

```text
<user_key> CHECKSIG <cosigner_key> CHECKSIGADD 2 NUMEQUAL
12960 CHECKSEQUENCEVERIFY VERIFY <recovery_key> CHECKSIG
```

The internal key has no known private key. To verify it, derive the BIP32 public child at `/0/0` from the even-Y [BIP341 NUMS point](https://bips.dev/341/) using `SHA256("ord.net auction wallet NUMS derivation v1")` as the chain code.
