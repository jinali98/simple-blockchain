# Simple Blockchain

A simple blockchain implementation in Go that demonstrates core blockchain concepts including proof-of-work mining, cryptographic hashing, and chain validation.

## Overview

This project implements a basic blockchain from scratch in Go, featuring:

- **Proof of Work (PoW)** mining algorithm
- **SHA-256** cryptographic hashing
- **Chain validation** to ensure integrity
- **Transaction tracking** (from/to/amount)

## Architecture

### Block Structure

Each block in the chain contains:

- `data`: Transaction information (from address, to address, amount)
- `hash`: Current block's SHA-256 hash
- `previousHash`: Hash of the previous block (creates the chain link)
- `timestamp`: Block creation time
- `pow`: Proof of work nonce (incremented during mining)

### Blockchain Structure

The blockchain maintains:

- `genesisBlock`: The first block in the chain
- `chain`: Array of all blocks
- `difficulty`: Mining difficulty (number of leading zeros required in hash)

## How It Works

### 1. Block Hashing

Each block's hash is calculated by concatenating:

- Previous block's hash
- Current block's data (JSON encoded)
- Timestamp
- Proof of work value

The concatenated string is then hashed using SHA-256.

### 2. Proof of Work Mining

The mining process:

1. Starts with `pow = 0`
2. Calculates the block hash
3. Checks if hash starts with required number of zeros (based on difficulty)
4. If not, increments `pow` and tries again
5. Continues until a valid hash is found

This makes it computationally expensive to add blocks, providing security.

### 3. Chain Validation

The blockchain validates itself by:

- Recalculating each block's hash
- Verifying each block's hash matches its stored hash
- Confirming each block's `previousHash` matches the previous block's hash

## Usage

### Running the Program

```bash
go run main.go
```

### Example Output

The program demonstrates:

1. Creating a blockchain with difficulty level 1
2. Adding two transaction blocks:
   - Transaction 1: 10 units from `0x1` to `0x2`
   - Transaction 2: 20 units from `0x1` to `0x3`
3. Validating the blockchain integrity
4. Displaying block details

### Code Example

```go
// Create blockchain with difficulty 1
blockchain := createBlockchain(1)

// Add transactions
blockchain.addNewBlock("0x1", "0x2", 10)
blockchain.addNewBlock("0x1", "0x3", 20)

// Validate the chain
isValid := blockchain.isValid()
```

## Key Functions

### `calculateHash() (string, error)`

Computes the SHA-256 hash of a block by combining its data, previous hash, timestamp, and proof of work value.

### `mine(difficulty int)`

Implements the proof-of-work algorithm by repeatedly calculating hashes until finding one that starts with the required number of zeros.

### `createBlockchain(difficulty int) Blockchain`

Initializes a new blockchain with a genesis block (the first block with hash "0").

### `addNewBlock(from string, to string, amount int)`

Creates a new block with transaction data, mines it, and adds it to the chain.

### `isValid() bool`

Validates the entire blockchain by checking hash integrity and chain links.

## Requirements

- Go 1.25 or higher

## Technical Details

### Security Features

- **Immutability**: Once a block is mined and added, changing it would require re-mining all subsequent blocks
- **Chain Linking**: Each block references the previous block's hash, creating a tamper-evident chain
- **Proof of Work**: Computational difficulty prevents spam and provides consensus

### Mining Difficulty

The difficulty parameter controls how many leading zeros the block hash must have:

- Difficulty 1: Hash must start with "0"
- Difficulty 2: Hash must start with "00"
- Difficulty 3: Hash must start with "000"

Higher difficulty exponentially increases mining time.
