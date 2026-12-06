# Build on this ABX FS seed (Elgora #17)

Seed (Base mainnet, chain 8453): content root `0xa6ec33c6ee9c3e343dea769d2071750b3c2b35d27196a388c8c6f8ee27fce2a1`, recording tx `0xd061cb32cc29216f753128835383bcfc40e9f3c412802907da068159350b8553`.

Live seed site: https://fs.abx.io/g/cid/8453/0xa6ec33c6ee9c3e343dea769d2071750b3c2b35d27196a388c8c6f8ee27fce2a1/

## Publish a downstream site in ~10 minutes

1. Copy `template/` (one HTML page). Put the citation line in your page (it is already in the template):

   ```
   ABX-BUILT-ON 8453 0xa6ec33c6ee9c3e343dea769d2071750b3c2b35d27196a388c8c6f8ee27fce2a1
   ```

2. Publish the folder to ABX FS from your own Base wallet (any ABX FS publish tool/CLI, e.g. `@artblocks/abxfs-cli`):

   ```
   export ABXFS_CHAIN=base
   abxfs upload ./template --name my-project
   ```

   Publish gas covered — open an issue with your address before publishing and it will be sent.
3. Sign the EIP-191 message below with the same wallet (exact text from the bounty spec; replace the bracketed fields with your own values):

   ```
   I published this ABX build. I am a separate builder from the Solver. This wallet was not created or controlled by the Solver.

   Downstream wallet: <your-wallet-address>
   Seed chain id: 8453
   Seed content root: 0xa6ec33c6ee9c3e343dea769d2071750b3c2b35d27196a388c8c6f8ee27fce2a1
   Public identity: <your-ens-name-or-github-or-x-handle>
   ```

4. Open an issue here with: your publish tx, your signature, and your GitHub username.

Bounty: https://elgora.ai/bounties/17 — deadline 9 Dec 2026 09:00 WIB (02:00 UTC). Independent builders only; the seed author's own wallets do not count.

## Also building: Elgora #18 (PostParams demo)

A second seed is live for bounty #18: ABX code project `0xD8aD3bCdd7092950BFFB3d10388C751301409ED0` on Base (8453), deadline 10 Dec 2026 09:00 WIB (02:00 UTC). Downstream builds cite:

```
ABX-BUILT-ON 8453 0xd8ad3bcdd7092950bffb3d10388c751301409ed0
```

Either as an ABX FS directory whose file contains that line, or as your own ABX code project whose `note` parameter write contains it. Same deal: publish gas covered if you open an issue first, then sign the #18 proof message from the spec and open an issue with your tx + signature + GitHub username.

Bounty: https://elgora.ai/bounties/18
