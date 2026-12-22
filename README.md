# Token Standards and Digital Credentials
Assignment 2.4 — Deploy two tokens

Student: Thierry Ngoga | Registration: BTI-20260389

## Contracts
- Voucher.sol: ERC-20 Voucher Token (VCH), zero decimals, owner-only minting.
- SkillBadge.sol: ERC-721 Skill Badge (SKILL), owner-only minting and transfers between nonzero addresses rejected.
- OpenZeppelin Contracts 5.0.2; Solidity ^0.8.20.
- skill-badge.json: actual demo metadata, referencing the badge image on IPFS.
- skill-badge.png: original demo badge artwork.

Metadata URI: ipfs://bafkreihcnjtjvoko4mjm2f7hb6hzxeguqgq4o3uvg6ckesx57txzz6mrle

Image URI: ipfs://bafkreicqb44r53fx6kw3srpujpbky7ldlsvm52fjoo3ibsk6hu2r52wc5e

## Reproduce in Remix
1. Open each Solidity file separately, compile using a compatible compiler (0.8.20 or later within the specified range).
2. Deploy both from the owner account on Remix VM for testing. Use value 0 wei.
3. As owner, call Voucher.mint(customer,100), then balanceOf(customer). Switch to customer and attempt mint; it should revert. Transfer 30 VCH to another customer.
4. As owner, call SkillBadge.mint(customer, metadata URI above). Call ownerOf(1), balanceOf(customer), tokenURI(1).
5. As the badge holder, attempt safeTransferFrom(holder,other,1); expect NonTransferable. Check ownerOf(1) again.
6. For a public testnet, connect MetaMask to Sepolia and deploy new instances. Local VM contracts are not on Sepolia.

## Evidence and limitations
Actual Remix VM results: owner minted 100 vouchers; unauthorized mint was rejected; transfer of 30 succeeded. SkillBadge #1 minted, balance 1, and holder transfer reverted with NonTransferable. ownerOf(1) and tokenURI(1) were read successfully.
The supplied local test JSON is a separate Ganache run, not Remix or Sepolia evidence; it used a placeholder URI and a 10-voucher transfer.
The MetaMask test wallet received 0.05 Sepolia ETH from Google Cloud. A Voucher constructor transaction appeared successful in Remix Desktop, but the deployed-instance list was empty and a later error was shown; contract addresses and both custom tokens in the wallet were not verified at the stopping point. No claim of completed Sepolia deployment or wallet import is made.

The badge is a classroom demonstration, not an official credential. Do not commit wallet passwords, recovery phrases or private keys.
