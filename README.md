# Relay 

[![Solana](https://img.shields.io/badge/Solana-1.18.11-14F195?logo=solana&logoColor=white)](https://solana.com)
[![Rust](https://img.shields.io/badge/Rust-1.70+-orange?logo=rust&logoColor=white)](https://www.rust-lang.org)
[![Actix-Web](https://img.shields.io/badge/Actix--Web-4.5.1-0066CC?logo=actix&logoColor=white)](https://actix.rs)
[![Tokio](https://img.shields.io/badge/Tokio-1.37.0-000000?logo=tokio&logoColor=white)](https://tokio.rs)
[![Redis](https://img.shields.io/badge/Redis-6.0+-DC382D?logo=redis&logoColor=white)](https://redis.io)
[![License](https://img.shields.io/badge/License-PGS0-blue)](https://github.com/0xNico/PGS-Zero/blob/main/People%20Governed%20Software%20License%200%20(PGS0).pdf)

[Documentation](#-table-of-contents) • [Architecture](#-architecture) • [Installation](#-installation) • [Configuration](#%EF%B8%8F-configuration) • [Usage](#-usage)

---

A high-performance, asynchronous shielded transaction relayer for the Dark Protocol legacy program on Solana. Built entirely in Rust using `actix-web`, `redis-rs`, `tokio`, and `solana-sdk/client`, Relay provides a robust and production-ready solution for processing anonymous shielded transactions on the Solana blockchain.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Development Status](#development-status)
- [License](#license)

## 🎯 Overview

Relay is a specialized transaction relayer designed to process "unshield" operations for the Dark Protocol legacy program. It acts as an intermediary service that:

- **Receives** shielded transaction requests from users
- **Processes** zero-knowledge proofs and transaction data
- **Relays** transactions to the Solana blockchain on behalf of users
- **Maintains** anonymity by handling the transaction submission process

The relayer enables users to perform private transactions without directly interacting with the Solana network, while maintaining the privacy guarantees of the Dark Protocol system.

## ✨ Features

- **🚀 High Performance**: Built with Rust for maximum speed and efficiency
- **⚡ Asynchronous Processing**: Utilizes Tokio for non-blocking I/O operations
- **🔄 Queue Management**: Redis-backed job queue for reliable transaction processing
- **🛡️ Retry Logic**: Automatic retry mechanism with exponential backoff for failed transactions
- **📊 Transaction Indexing**: Chain indexer for tracking and processing blockchain events
- **🔍 Monitoring**: Built-in transaction fetching and maintenance utilities
- **🌐 Web API**: RESTful API endpoints for status checking and job submission
- **🔐 Secure**: Proper keypair management and transaction signing

## 🏗️ Architecture

Relay follows a modular architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                      Web API Layer                          │
│                  (actix-web HTTP Server)                     │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    Handlers Module                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │  Job Queue   │  │ Unshield     │  │ Transaction  │    │
│  │              │  │ Processor    │  │ Sender       │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                     Core Module                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│  │   Queue      │  │   Chain      │  │  Utilities   │    │
│  │  Manager     │  │  Indexer     │  │              │    │
│  └──────────────┘  └──────────────┘  └──────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    External Services                         │
│  ┌──────────────┐  ┌──────────────┐                         │
│  │    Redis     │  │   Solana     │                         │
│  │   (Queue)    │  │     RPC      │                         │
│  └──────────────┘  └──────────────┘                         │
└──────────────────────────────────────────────────────────────┘
```

### Component Overview

#### **Handlers Module** (`src/handlers/`)
Contains the main business logic for processing transactions:

- **`job_queue.rs`**: Manages job submission and enqueuing. Transforms raw job data into the format expected by the processing pipeline.
- **`unshield_processor.rs`**: Core processor that creates Solana transactions from job data. Handles instruction building, transaction pooling, and coordination with the transaction sender.
- **`transaction_sender.rs`**: Responsible for sending transactions to the Solana network with retry logic, exponential backoff, and commitment level management.
- **`token_account.rs`**: Utilities for managing associated token accounts on Solana.
- **`transaction_manager.rs`**: Additional transaction management utilities.

#### **Core Module** (`src/core/`)
Provides foundational services and utilities:

- **`queue_manager.rs`**: Redis-backed queue manager that processes jobs asynchronously. Continuously polls for new jobs and dispatches them to the unshield processor.
- **`chain_indexer.rs`**: Indexes and tracks transactions on the Solana blockchain. Handles transaction parsing, deduplication, and historical data retrieval.
- **`utilities.rs`**: Common utility functions including:
  - Hex encoding/decoding
  - Nonce generation
  - Public inputs parsing
  - Number formatting and conversion

#### **Monitoring Module** (`src/monitoring/`)
Provides observability and maintenance:

- **`transaction_fetcher.rs`**: Fetches recent transactions from the blockchain for monitoring purposes.
- **`maintenance.rs`**: Housekeeping tasks and periodic maintenance operations.

#### **Utils Module** (`src/utils/`)
Development and debugging utilities:

- **`gap_checker.rs`**: Checks for gaps in transaction sequences
- **`usdc_finder.rs`**: Utility for finding USDC-related transactions
- **`tx_finder.rs`**: General transaction finding utilities
- **`db_reset.rs`**: Database reset utilities
- **`data_cleaner.rs`**: Data cleaning and nullification utilities

#### **Settings Module** (`src/settings/`)
Configuration management:

- **`constants.rs`**: Global constants and configuration values

## 🔄 How It Works

### Transaction Flow

1. **Job Submission**: A user submits a shielded transaction request containing:
   - Input data (encrypted transaction details)
   - Zero-knowledge proof
   - External data (public inputs)
   - Action type
   - Owner address

2. **Job Queue**: The job is added to the Redis-backed queue via `add_unshield_job()`, which:
   - Parses the external data into `PublicInputs` structure
   - Transforms the data format
   - Enqueues the job for processing

3. **Job Processing**: The queue manager continuously processes jobs:
   - Dequeues jobs from Redis
   - Converts transaction data into `JobData` structure
   - Passes jobs to the unshield processor

4. **Transaction Creation**: The unshield processor:
   - Creates Solana instructions from the job data
   - Builds transactions with configurable instructions per transaction
   - Signs transactions with the admin keypair
   - Groups instructions into transaction pools

5. **Transaction Submission**: The transaction sender:
   - Sends transactions to Solana RPC
   - Implements retry logic with exponential backoff
   - Uses confirmed commitment level for reliability
   - Handles blockhash refresh on retries

6. **Confirmation**: Transactions are confirmed on-chain with proper commitment levels, ensuring reliable execution.

### Key Data Structures

**JobData**: Contains all information needed to process an unshield transaction:
```rust
pub struct JobData {
    pub input: Vec<u8>,      // Encrypted input data
    pub proof: Vec<u8>,      // Zero-knowledge proof
    pub action: String,      // Transaction action type
    pub ext_data: Vec<u8>,   // Public external data
    pub owner: String,       // Transaction owner address
}
```

**PublicInputs**: Parsed public inputs from external data:
```rust
pub struct PublicInputs {
    pub recipient: Vec<u8>,
    pub ext_amount: Vec<u8>,
    pub relayer: Vec<u8>,
    pub fee: Vec<u8>,
    pub merkle_tree_pubkey_bytes: Vec<u8>,
    pub merkle_tree_index: u8,
    pub encrypted_output1: Vec<u8>,
    pub nonce1: Vec<u8>,
    pub sender_throw_away_pubkey1: Vec<u8>,
    // ... and more
}
```

## 📦 Prerequisites

- **Rust**: Version 1.70+ (2021 edition)
- **Redis**: Version 6.0+ (for job queue management)
- **Solana CLI**: For keypair management (optional)
- **Environment Variables**: See [Configuration](#configuration) section

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd relay
   ```

2. **Install Rust dependencies**:
   ```bash
   cargo build --release
   ```

3. **Set up Redis**:
   ```bash
   # Using Docker
   docker run -d -p 6379:6379 redis:latest
   
   # Or install locally
   # Follow Redis installation guide for your OS
   ```

4. **Configure environment variables**:
   Create a `.env` file in the project root (see [Configuration](#configuration))

5. **Run the application**:
   ```bash
   cargo run --release
   ```

## ⚙️ Configuration

Create a `.env` file in the project root with the following variables:

```env
# Solana RPC Configuration
RPC_URL=https://api.mainnet-beta.solana.com
# Or for devnet:
# RPC_URL=https://api.devnet.solana.com

# Admin Keypair
ADMIN_KEYPAIR_PATH=/path/to/your/keypair.json

# Transaction Configuration
IX_PER_TX=5  # Number of instructions per transaction

# Redis Configuration
REDIS_URL=localhost:6379
REDIS_USERNAME=default
REDIS_PASSWORD=your_redis_password

# Logging
RUST_LOG=actix_web=info,info
```

### Configuration Details

- **RPC_URL**: Solana RPC endpoint. Use mainnet for production, devnet for testing.
- **ADMIN_KEYPAIR_PATH**: Path to the JSON keypair file that will sign transactions. This keypair must have sufficient SOL for transaction fees.
- **IX_PER_TX**: Maximum number of instructions to include in a single transaction. Adjust based on transaction size limits.
- **REDIS_***: Redis connection details for the job queue.
- **RUST_LOG**: Logging level configuration. Options: `error`, `warn`, `info`, `debug`, `trace`.

## 💻 Usage

### Starting the Web Server

The main application starts an HTTP server on `127.0.0.1:3000`:

```bash
cargo run --release
```

The server provides a status endpoint at `http://127.0.0.1:3000/` that returns the current operational status and RPC connection information.

### Starting the Queue Processor

The queue manager runs as a separate process that continuously processes jobs:

```bash
# The queue manager is in src/core/queue_manager.rs
# It can be run as a separate binary or integrated into the main application
```

### API Endpoints

- **GET `/`**: Health check and status endpoint
  - Returns: Operational status and RPC connection status

### Adding Jobs

Jobs are typically added programmatically through the `add_unshield_job()` function:

```rust
use crate::handlers::job_queue::{add_unshield_job, JobData};
use crate::core::queue_manager::UnshieldQueue;

let job_data = JobData::new(
    input_bytes,
    proof_bytes,
    "unshield".to_string(),
    ext_data_bytes,
    owner_address,
);

add_unshield_job(queue, job_data).await?;
```

## 🏗️ Project Structure

```
relay/
├── src/
│   ├── main.rs                 # Main entry point, HTTP server
│   ├── validators.rs           # Validation utilities
│   │
│   ├── handlers/               # Business logic handlers
│   │   ├── mod.rs
│   │   ├── job_queue.rs        # Job submission and management
│   │   ├── unshield_processor.rs  # Core transaction processor
│   │   ├── transaction_sender.rs  # Transaction submission with retries
│   │   ├── token_account.rs    # Token account utilities
│   │   └── transaction_manager.rs
│   │
│   ├── core/                   # Core services
│   │   ├── mod.rs
│   │   ├── queue_manager.rs    # Redis queue manager
│   │   ├── chain_indexer.rs    # Blockchain indexer
│   │   └── utilities.rs        # Common utilities
│   │
│   ├── monitoring/             # Monitoring and maintenance
│   │   ├── mod.rs
│   │   ├── transaction_fetcher.rs
│   │   └── maintenance.rs
│   │
│   ├── settings/               # Configuration
│   │   └── constants.rs
│   │
│   └── utils/                  # Development utilities
│       ├── mod.rs
│       ├── gap_checker.rs
│       ├── usdc_finder.rs
│       ├── tx_finder.rs
│       ├── db_reset.rs
│       └── data_cleaner.rs
│
├── Cargo.toml                  # Rust dependencies
├── README.md                   # This file
└── .env                        # Environment variables (create this)
```

## 🚧 Development Status

**⚠️ Active Development**

Relay is currently in active development and is **not yet ready for production use**. The project requires:

- ✅ Core functionality implemented
- 🔄 Comprehensive testing
- 📝 Multiple Request-for-Comments (RFC) reviews
- 🔒 Security audits
- 📊 Performance benchmarking
- 🧪 Integration testing

### Current Status

- **Core Architecture**: ✅ Implemented
- **Transaction Processing**: ✅ Implemented
- **Queue Management**: ✅ Implemented
- **Error Handling**: 🔄 In progress
- **Comprehensive Testing**: 🔄 Pending
- **Production Hardening**: 🔄 Pending

### Production Relayer

For production use, refer to the TypeScript-based relayer:

[Light Protocol Relayer Repository 💡](https://github.com/darkprotocolhq/relay/blob/main/light-relayer-master.zip)

The production relayer requires understanding of the base architecture for efficient setup and monitoring.

## 🔒 Security Considerations

- **Keypair Management**: Store admin keypairs securely. Never commit keypairs to version control.
- **Environment Variables**: Keep `.env` files secure and never commit them.
- **Network Security**: Use secure RPC endpoints and consider rate limiting.
- **Transaction Validation**: Always validate transaction data before processing.
- **Error Handling**: Implement proper error handling to prevent information leakage.

## 🤝 Contributing

This project is in active development. Contributions are welcome, but please:

1. Open an issue to discuss major changes
2. Follow Rust best practices and conventions
3. Add tests for new functionality
4. Update documentation as needed

## 📄 License

This project is licensed under the **People Governed Software 0 (PGS0)** license.

[View License Details](https://github.com/0xNico/PGS-Zero/blob/main/People%20Governed%20Software%20License%200%20(PGS0).pdf)

## 🙏 Acknowledgments

- Based on the Light Protocol Relayer architecture
- Built with the Solana ecosystem tools
- Inspired by privacy-preserving blockchain technologies

---

**Built with 🦀 Rust for performance and reliability**
