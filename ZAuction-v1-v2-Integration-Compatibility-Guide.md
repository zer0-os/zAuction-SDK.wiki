## dapp ZAuctionV1/V2Backwards Compatibility Changes Guide:
1. Upgrade to zAuction-sdk version  `0.0.45`
2. Replace the following calls with their new equivalents
 * `isZAuctionApprovedToTransferNft`-> `isZAuctionApprovedToTransferNftByBid`
 * `approveZAuctionTransferNft` -> `approveZAuctionTransferNftByBid`
 * `getZAuctionSpendAllowance` -> `getZAuctionSpendAllowanceByBid`
 * `approveZAuctionSpendTradeTokens` -> `approveZAuctionSpendTradeTokensByBid`

The main difference here being that the bid will be needed to be included when you call these methods

Including below are the places where these changes need to be made

```ts
isZAuctionApprovedToTransferNftByBid: async (
account: string,
bid: Bid
)
```

1. https://github.com/zer0-os/zNS-dapp/blob/7c33acf75cb64f6802d6f79381b71a9110b94aac/src/containers/flows/SetBuyNow/index.tsx#L52

2. https://github.com/zer0-os/zNS-dapp/blob/dd926234cfc1afda0f4dab161d172f8d4789c2f6/src/containers/flows/AcceptBid/AcceptBid.tsx#L103

---

```ts
approveZAuctionTransferNftByBid: async (
      signer: ethers.Signer,
      bid: Bid
    ): Promise<ethers.ContractTransaction>
```

1. https://github.com/zer0-os/zNS-dapp/blob/7c33acf75cb64f6802d6f79381b71a9110b94aac/src/containers/flows/SetBuyNow/index.tsx#L82

2. https://github.com/zer0-os/zNS-dapp/blob/dd926234cfc1afda0f4dab161d172f8d4789c2f6/src/containers/flows/AcceptBid/AcceptBid.tsx#L133

---


```ts
    getZAuctionSpendAllowanceByBid: async (
      account: string,
      bid: Bid
    ): Promise<ethers.BigNumber>
```

1. https://github.com/zer0-os/zNS-dapp/blob/7c33acf75cb64f6802d6f79381b71a9110b94aac/src/containers/flows/BuyNow/index.tsx#L124

---

```ts
    approveZAuctionSpendTradeTokensByBid: async (
      signer: ethers.Signer,
      bid: Bid
    ): Promise<ethers.ContractTransaction>
```

1. https://github.com/zer0-os/zNS-dapp/blob/7c33acf75cb64f6802d6f79381b71a9110b94aac/src/containers/flows/BuyNow/index.tsx#L67

