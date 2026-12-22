# CAW Name Marketplace — QL1

A directory and fee-free marketplace for every CAW name minted on QL1, read
directly from the CawName contract
(`0x864f08Af11F6DC2c0De42562e4664d4f033D393f`, QL1 chain id 766) in the
visitor's browser — no server and no stored list.

- Order: names starting with a digit first, then alphabetical by default
- Search: substring match
- Length filter: 1–7 characters individually, 8+ grouped
- Sort: alphabetical, length, newest/token ID, or listing price
- Filters: all names, listed only, or the connected wallet's names
- Rows show token ID, length, owner, listing price, expiry, and deposited qCAW
- Trading is priced in qCAW with no marketplace fee; the seller receives the
  full price. Deposited qCAW inside a name moves with the NFT.
- Listings expire after 30 days (price updates extend by 30 days). Expired,
  transferred-away, or approval-revoked listings are excluded from
  "listed only", price sorting, and buying, and can be cleared by anyone
  via `cancelStale`; the seller can always cancel their own listing.

The marketplace contract address is the `MARKETPLACE` constant near the top of
`index.html`. While it is empty, the site honestly shows that deployment is
pending and trading remains disabled.

Site: https://cawname.qql1.com/

Developed by the community. MIT license.
