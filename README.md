# TrustForge Identity Protocol

[![Clarity](https://img.shields.io/badge/clarity-v3-blue.svg)](https://clarity.tools/)
[![Stacks](https://img.shields.io/badge/stacks-blockchain-purple.svg)](https://stacks.co/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

> Revolutionary decentralized identity verification ecosystem leveraging advanced cryptographic primitives and dynamic trust mechanisms.

## Overview

TrustForge establishes a new paradigm for digital identity management by seamlessly integrating zero-knowledge cryptography with community-driven reputation systems. This protocol empowers users with sovereign control over their digital identities while enabling verifiers to establish trust through mathematically provable claims and behavioral attestations.

### Core Innovations

- **Cryptographic Anonymity**: Zero-knowledge proof integration for privacy-preserving verification
- **Adaptive Trust Scoring**: Decentralized governance mechanisms for dynamic reputation management
- **Self-Sovereign Credentials**: Multi-authority credential orchestration with user control
- **Quantum-Resistant Recovery**: Advanced recovery protocols for identity preservation
- **Universal Validation**: Cross-chain interoperability for seamless identity verification

## Architecture

The TrustForge protocol consists of three primary components:

1. **Identity Registry**: Core identity management with cryptographic hashes
2. **Credential System**: Verifiable credential issuance and lifecycle management
3. **Zero-Knowledge Proofs**: Privacy-preserving verification mechanisms

### Data Structures

#### Identity Registry

```clarity
identities: principal -> {
  hash: (buff 32),
  credentials: (list 10 principal),
  reputation-score: uint,
  recovery-address: (optional principal),
  last-updated: uint,
  status: (string-ascii 20)
}
```

#### Credential System

```clarity
credentials: {issuer: principal, nonce: uint} -> {
  subject: principal,
  claim-hash: (buff 32),
  expiration: uint,
  revoked: bool,
  metadata: (string-utf8 256)
}
```

#### ZK Proof Repository

```clarity
zero-knowledge-proofs: (buff 32) -> {
  prover: principal,
  verified: bool,
  timestamp: uint,
  proof-data: (buff 1024)
}
```

## Getting Started

### Prerequisites

- [Clarinet CLI](https://github.com/hirosystems/clarinet) v2.0+
- Node.js v18+
- [Stacks Wallet](https://wallet.hiro.so/) for testing

### Installation

```bash
# Clone the repository
git clone https://github.com/justina-smith/trust-forge.git
cd trust-forge

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

### Quick Start

1. **Deploy the contract**:

   ```bash
   clarinet deploy
   ```

2. **Register an identity**:

   ```clarity
   (contract-call? .trust-forge register-identity 0x... (some 'SP1...))
   ```

3. **Issue a credential**:

   ```clarity
   (contract-call? .trust-forge issue-credential 'SP2... 0x... u1000 u"Professional Certification")
   ```

## API Reference

### Public Functions

#### Identity Management

##### `register-identity`

Registers a new identity in the protocol.

```clarity
(register-identity (identity-hash (buff 32)) (recovery-addr (optional principal)))
```

**Parameters:**

- `identity-hash`: Cryptographic hash representing the identity
- `recovery-addr`: Optional recovery address for account restoration

**Returns:** `(response bool uint)`

**Errors:**

- `u1001`: Already registered
- `u1008`: Invalid input
- `u1010`: Invalid recovery address

##### `initiate-recovery`

Initiates identity recovery using the designated recovery address.

```clarity
(initiate-recovery (identity principal) (new-hash (buff 32)))
```

#### Zero-Knowledge Proofs

##### `submit-proof`

Submits a zero-knowledge proof for verification.

```clarity
(submit-proof (proof-hash (buff 32)) (proof-data (buff 1024)))
```

##### `verify-proof`

Verifies a submitted zero-knowledge proof (admin only).

```clarity
(verify-proof (proof-hash (buff 32)))
```

#### Credential Management

##### `issue-credential`

Issues a verifiable credential to a subject.

```clarity
(issue-credential (subject principal) (claim-hash (buff 32)) (expiration uint) (metadata (string-utf8 256)))
```

##### `revoke-credential`

Revokes a previously issued credential.

```clarity
(revoke-credential (issuer principal) (nonce uint))
```

#### Reputation System

##### `update-reputation`

Updates the reputation score for a given identity (admin only).

```clarity
(update-reputation (subject principal) (score-change int))
```

### Read-Only Functions

#### `get-identity`

Retrieves identity information for a given principal.

```clarity
(get-identity (identity principal))
```

#### `get-credential`

Retrieves credential information by issuer and nonce.

```clarity
(get-credential (issuer principal) (nonce uint))
```

#### `verify-credential`

Verifies if a credential is valid (not revoked and not expired).

```clarity
(verify-credential (issuer principal) (nonce uint))
```

#### `get-proof`

Retrieves zero-knowledge proof information.

```clarity
(get-proof (proof-hash (buff 32)))
```

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| 1000 | `ERR-NOT-AUTHORIZED` | Caller not authorized for this operation |
| 1001 | `ERR-ALREADY-REGISTERED` | Identity already registered |
| 1002 | `ERR-NOT-REGISTERED` | Identity not found in registry |
| 1003 | `ERR-INVALID-PROOF` | Invalid zero-knowledge proof |
| 1004 | `ERR-INVALID-CREDENTIAL` | Invalid credential reference |
| 1005 | `ERR-EXPIRED-CREDENTIAL` | Credential has expired |
| 1006 | `ERR-REVOKED-CREDENTIAL` | Credential has been revoked |
| 1007 | `ERR-INVALID-SCORE` | Invalid reputation score |
| 1008 | `ERR-INVALID-INPUT` | Invalid input parameters |
| 1009 | `ERR-INVALID-EXPIRATION` | Invalid expiration timestamp |
| 1010 | `ERR-INVALID-RECOVERY-ADDRESS` | Invalid recovery address |
| 1011 | `ERR-INVALID-PROOF-DATA` | Invalid proof data format |

## Configuration Constants

| Constant | Value | Description |
|----------|-------|-------------|
| `MIN-REPUTATION-SCORE` | 0 | Minimum reputation score |
| `MAX-REPUTATION-SCORE` | 1000 | Maximum reputation score |
| `MIN-EXPIRATION-BLOCKS` | 1 | Minimum expiration period |
| `MAX-METADATA-LENGTH` | 256 | Maximum metadata length |
| `MINIMUM-PROOF-SIZE` | 64 | Minimum proof data size |

## Testing

Run the comprehensive test suite:

```bash
# Run all tests
npm test

# Run tests with coverage
npm run test:report

# Watch mode for development
npm run test:watch

# Check contracts
clarinet check
```

### Test Coverage

The test suite covers:

- Identity registration and validation
- Credential lifecycle management
- Zero-knowledge proof submission and verification
- Reputation system functionality
- Recovery mechanisms
- Error handling and edge cases

## Security Considerations

### Best Practices

1. **Identity Hash Generation**: Use cryptographically secure random generators
2. **Recovery Address**: Set to a secure, offline-stored address
3. **Proof Data**: Ensure proof data meets minimum size requirements
4. **Expiration Times**: Set reasonable expiration periods for credentials
5. **Admin Operations**: Limit admin functions to trusted principals only

### Known Limitations

- Maximum 10 credentials per identity
- Proof data limited to 1024 bytes
- Metadata limited to 256 UTF-8 characters
- Admin-controlled proof verification (future versions will implement decentralized verification)

## Roadmap

### Phase 1: Core Protocol ✅

- [x] Identity registration system
- [x] Credential management
- [x] Basic reputation scoring
- [x] Recovery mechanisms

### Phase 2: Enhanced Security 🚧

- [ ] Decentralized proof verification
- [ ] Multi-signature admin controls
- [ ] Time-locked admin operations
- [ ] Enhanced recovery mechanisms

### Phase 3: Advanced Features 📋

- [ ] Cross-chain identity bridging
- [ ] Batch operations for gas optimization
- [ ] Advanced reputation algorithms
- [ ] Integration with external oracles

### Phase 4: Ecosystem Integration 📋

- [ ] Wallet integration SDKs
- [ ] DApp integration libraries
- [ ] Mobile application support
- [ ] Enterprise API endpoints

## Contributing

We welcome contributions from the community! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup

```bash
# Install development dependencies
npm install

# Run linting
clarinet check

# Run tests in watch mode
npm run test:watch
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Stacks Foundation](https://stacks.org) for blockchain infrastructure
- [Clarity Language](https://clarity-lang.org) for smart contract capabilities
- Community contributors and early adopters
