# Pet Record

## Project Description
The Pet Record contract provides a simple system for storing pet information on the Stellar blockchain. It allows pet owners to record details about their pets, creating an immutable record that can be accessed when needed. This enables veterinarians and pet care services to access verified pet information. The contract uses minimal storage to keep costs low while ensuring data persistence.

This contract is perfect for pet owners, veterinarians, or pet care services that need to maintain permanent records of pet information. By storing pet records on the blockchain, you create a verifiable and tamper-proof system where pet information cannot be lost or altered. Veterinarians can access verified pet medical history, and pet owners can maintain permanent records of their pets' information. This makes it ideal for medical records, vaccination history, microchip information, or any pet-related data that needs to be preserved.

**Key Benefits:**
- **Permanent Records**: Pet information stored permanently on the blockchain
- **Verifiable**: Veterinarians can verify pet information authenticity
- **Medical History**: Maintain complete medical records for pets
- **No Data Loss**: Pet records cannot be lost or accidentally deleted
- **Accessible**: Pet information accessible from anywhere
- **Cost-Effective**: Low storage costs for pet record management

![Contract Explorer](img/contract-explorer.png)

**Contract Address:** `CCZGPFS7Y6LMM4F4LSPZD6C66TG4POKXIK6U6WAH6KGJVACTOKWVQ5DW`

**View on Stellar Expert:** [https://stellar.expert/explorer/testnet/contract/CCZGPFS7Y6LMM4F4LSPZD6C66TG4POKXIK6U6WAH6KGJVACTOKWVQ5DW](https://stellar.expert/explorer/testnet/contract/CCZGPFS7Y6LMM4F4LSPZD6C66TG4POKXIK6U6WAH6KGJVACTOKWVQ5DW)

## Features
- Simple getter function to retrieve pet records
- Simple setter function to record pet information
- Basic storage model using address-to-pet-info mapping
- Minimal, gas-efficient logic

## Building the Contract

To build use:
```bash
stellar contract build
```

## Deploy to Testnet
Run:

```bash
stellar contract deploy \
  --wasm target/wasm32v1-none/release/project-19.wasm \
  --source-account alice \
  --network testnet \
  --alias project-19
```


