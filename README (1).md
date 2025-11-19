# Daily Quote

## Project Description
The Daily Quote contract provides a simple system for managing daily quotes on the Stellar blockchain. It allows setting and retrieving a daily quote, creating a permanent record of inspirational or meaningful messages. This blockchain-based approach ensures that quotes cannot be lost or accidentally deleted, making it ideal for applications that want to maintain a historical record of daily quotes. The contract is perfect for quote-of-the-day services, motivational apps, or any platform that needs to store and retrieve quotes permanently.

This contract is ideal for applications that want to provide daily inspiration, motivation, or wisdom to users. By storing quotes on the blockchain, you create a permanent historical record that can be accessed and verified by anyone. This is perfect for motivational apps, educational platforms, social media services, or any application that wants to share meaningful content with users while maintaining a verifiable history.

**Key Benefits:**
- **Historical Record**: Complete history of all daily quotes is maintained
- **Permanent Storage**: Quotes are stored permanently and cannot be lost
- **Public Access**: Anyone can access and verify the quote history
- **Transparency**: All quotes are publicly verifiable on the blockchain
- **No Censorship**: Once stored, quotes cannot be removed or altered
- **Cost-Effective**: Low storage costs for maintaining quote archives

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CD22TSDRVXLKEXPZPAVEISG7T2N5L6JFJD63OFCW3NTASAWAIZBPB7PB`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CD22TSDRVXLKEXPZPAVEISG7T2N5L6JFJD63OFCW3NTASAWAIZBPB7PB](https://stellar.expert/explorer/testnet/contract/CD22TSDRVXLKEXPZPAVEISG7T2N5L6JFJD63OFCW3NTASAWAIZBPB7PB)

## Features
- Simple getter function to retrieve the current quote
- Simple setter function to set the daily quote
- Basic storage model for quote management
- Minimal, gas-efficient logic

## Functions
- `set_quote(quote)` - Sets the daily quote
- `get_quote()` - Returns the current daily quote

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-9.wasm \
  --source-account alice \
  --network testnet \
  --alias project-9
```


