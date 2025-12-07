# Design Document

## Overview

The Custody and Key Management System is a production-grade, microservices-based platform for institutional digital asset custody. The system provides military-grade security through Hardware Security Module (HSM) integration, Multi-Party Computation (MPC) for distributed key management, and comprehensive audit capabilities meeting SOC 2 Type II, ISO 27001, and FIPS 140-2 Level 3 compliance standards.

The architecture consists of 8 specialized microservices orchestrated to provide secure key generation, storage, and signing operations while maintaining high availability (99.99% uptime) and processing capacity (1000+ transactions/hour). The system addresses critical production challenges including compromised node recovery, partial HSM failure handling, delayed withdrawal management, and regulatory compliance.

### Key Design Principles

1. **Defense in Depth**: Multiple layers of security controls with no single point of failure
2. **Principle of Least Privilege**: Services and users have minimum necessary permissions
3. **Fail-Safe Defaults**: System defaults to secure state on errors or ambiguous conditions
4. **Complete Mediation**: Every access to resources is checked for authorization
5. **Separation of Duties**: Critical operations require multiple independent parties
6. **Auditability**: All operations are logged immutably for forensic analysis
7. **Zero Trust**: All service-to-service communication is authenticated and encrypted

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        WebUI[Web Dashboard]
        API[REST API Gateway]
        CLI[CLI Tools]
    end

    subgraph "API Gateway & Auth"
        Gateway[API Gateway<br/>Rate Limiting, DDoS Protection]
        Auth[Authentication Service<br/>MFA, RBAC, Session Management]
    end

    subgraph "Core Services"
        WalletMgr[Wallet Manager Service<br/>Go - Wallet Lifecycle]
        TxService[Transaction Service<br/>Go - Transaction Processing]
        ApprovalSvc[Approval Service<br/>Go - Multi-Party Approval]
        KeyMgr[Key Manager Service<br/>Go - HD Key Derivation]
    end

    subgraph "Security Services"
        SigningSvc[Signing Service<br/>Go - Transaction Signing]
        HSMSvc[HSM Service<br/>C++ - Hardware Security]
        MPCSvc[MPC Service<br/>Python - Threshold Signatures]
    end

    subgraph "Compliance & Risk"
        ComplianceSvc[Compliance Service<br/>Java - Regulatory Reporting]
        RiskEngine[Risk Scoring Engine<br/>Real-time Risk Assessment]
        SanctionsScreen[Sanctions Screening<br/>OFAC, UN, EU Lists]
    end

    subgraph "Infrastructure Services"
        Monitoring[Monitoring & Alerting<br/>Prometheus, Grafana]
        AuditLog[Audit Log Service<br/>Immutable Event Store]
        Reconciliation[Reconciliation Service<br/>Balance Verification]
        NodeMonitor[Blockchain Node Monitor<br/>Health Checks]
    end

    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL<br/>Transactional Data)]
        TimescaleDB[(TimescaleDB<br/>Time-Series Metrics)]
        Redis[(Redis<br/>Cache & Sessions)]
        Vault[(HashiCorp Vault<br/>Secrets Management)]
    end

    subgraph "Blockchain Layer"
        BTCNode[Bitcoin Node]
        ETHNode[Ethereum Node]
        SOLNode[Solana Node]
        OtherNodes[Other Blockchain Nodes]
    end

    subgraph "External Services"
        HSMHardware[Physical HSM<br/>FIPS 140-2 Level 3]
        BackupStorage[Encrypted Backup<br/>Geographically Distributed]
        NotificationSvc[Notification Service<br/>Email, SMS, Push]
    end

    WebUI --> Gateway
    API --> Gateway
    CLI --> Gateway
    
    Gateway --> Auth
    Gateway --> WalletMgr
    Gateway --> TxService
    Gateway --> ComplianceSvc
    
    Auth --> Redis
    Auth --> PostgreSQL
    
    WalletMgr --> KeyMgr
    WalletMgr --> AuditLog
    WalletMgr --> PostgreSQL
    
    TxService --> ApprovalSvc
    TxService --> SigningSvc
    TxService --> RiskEngine
    TxService --> SanctionsScreen
    TxService --> AuditLog
    
    ApprovalSvc --> PostgreSQL
    ApprovalSvc --> NotificationSvc
    
    SigningSvc --> HSMSvc
    SigningSvc --> MPCSvc
    
    HSMSvc --> HSMHardware
    MPCSvc --> HSMSvc
    
    KeyMgr --> HSMSvc
    KeyMgr --> Vault
    
    ComplianceSvc --> AuditLog
    ComplianceSvc --> PostgreSQL
    
    RiskEngine --> PostgreSQL
    RiskEngine --> Redis
    
    Reconciliation --> PostgreSQL
    Reconciliation --> BTCNode
    Reconciliation --> ETHNode
    Reconciliation --> SOLNode
    
    NodeMonitor --> BTCNode
    NodeMonitor --> ETHNode
    NodeMonitor --> SOLNode
    NodeMonitor --> OtherNodes
    
    Monitoring --> TimescaleDB
    AuditLog --> PostgreSQL
    
    WalletMgr --> BackupStorage
    KeyMgr --> BackupStorage
```

### Service Responsibilities

#### Wallet Manager Service (Go)
- Wallet lifecycle management (create, update, archive)
- Multi-signature wallet configuration (2-of-3 to 7-of-10)
- Address generation and management
- Wallet balance tracking and caching
- Hot/cold wallet classification and rebalancing
- Integration with Key Manager for HD key derivation

#### Transaction Service (Go)
- Transaction creation and validation
- Transaction lifecycle management (pending, approved, signed, broadcast, confirmed)
- Blockchain-specific transaction formatting (Bitcoin, Ethereum, Solana, etc.)
- Gas fee estimation and optimization
- Transaction batching and consolidation
- Fee bumping (RBF, gas price increase)
- Integration with Approval Service for workflow routing

#### Signing Service (Go)
- Cryptographic signing operations
- HSM integration via PKCS#11
- MPC threshold signature coordination
- Signature verification
- Nonce management for ECDSA signatures
- Support for multiple signature algorithms (ECDSA, EdDSA, Schnorr)

#### Approval Service (Go)
- Multi-party approval workflow engine
- Approval policy configuration and enforcement
- Approval request routing based on transaction risk and value
- Time-based approval windows and expiration
- Approval notification and tracking
- Separation of duties enforcement

#### Key Manager Service (Go)
- Hierarchical Deterministic (HD) key derivation (BIP32/BIP44)
- Master key generation and storage in HSM
- Key derivation path management
- Key rotation orchestration
- Key backup and recovery coordination
- Integration with HSM Service for key operations

#### HSM Service (C++)
- PKCS#11 interface to physical HSM hardware
- Key generation within HSM boundary
- Cryptographic operations (sign, verify, encrypt, decrypt)
- HSM session management and connection pooling
- HSM failover and redundancy
- Performance optimization for high-throughput signing

#### MPC Service (Python)
- Distributed key generation (DKG) protocol
- Threshold signature generation using Shamir's Secret Sharing
- Signer node coordination and communication
- Partial signature aggregation
- Fault tolerance for unavailable signer nodes
- Support for multiple MPC protocols (GG20, FROST)

#### Compliance Service (Java)
- Regulatory report generation (SOC 2, ISO 27001, GDPR)
- Proof of reserves generation and verification
- Travel rule compliance (FATF requirements)
- Suspicious Activity Report (SAR) generation
- Data retention policy enforcement
- Audit log analysis and compliance verification

### Technology Stack

#### Programming Languages
- **Go**: Core services (Wallet Manager, Transaction Service, Signing Service, Approval Service, Key Manager)
  - Chosen for: Performance, concurrency, strong typing, excellent standard library
- **C++**: HSM Service
  - Chosen for: Low-level hardware integration, PKCS#11 compatibility, performance
- **Python**: MPC Service
  - Chosen for: Rich cryptographic libraries, MPC protocol implementations
- **Java**: Compliance Service
  - Chosen for: Enterprise integration, regulatory reporting libraries

#### Cryptographic Libraries
- **libsecp256k1**: ECDSA signatures for Bitcoin and Ethereum
- **ed25519-dalek**: EdDSA signatures for Solana and Cardano
- **threshold-crypto**: Threshold signature schemes
- **shamir-secret-sharing**: Secret sharing for key backup and MPC

#### HSM Integration
- **PKCS#11**: Standard interface for HSM communication
- **SoftHSM**: Development and testing HSM emulator
- **Thales Luna HSM**: Production HSM (FIPS 140-2 Level 3 certified)
- **AWS CloudHSM**: Cloud-based HSM for hybrid deployments

#### Blockchain Integration
- **btcd**: Bitcoin full node and RPC client
- **geth**: Ethereum full node and JSON-RPC client
- **solana-go**: Solana RPC client
- **bitcoinjs-lib**: Bitcoin transaction construction
- **ethers.js**: Ethereum transaction construction and signing

#### Data Storage
- **PostgreSQL 14+**: Primary transactional database with ACID guarantees
- **TimescaleDB**: Time-series metrics and monitoring data
- **Redis 7+**: Caching, session storage, rate limiting
- **HashiCorp Vault**: Secrets management and encryption-as-a-service

#### Infrastructure
- **Kubernetes**: Container orchestration and service management
- **Istio**: Service mesh for secure service-to-service communication
- **Prometheus**: Metrics collection and alerting
- **Grafana**: Monitoring dashboards and visualization
- **ELK Stack**: Centralized logging (Elasticsearch, Logstash, Kibana)
- **Jaeger**: Distributed tracing

#### Security
- **OAuth 2.0 + OIDC**: Authentication and authorization
- **TOTP (RFC 6238)**: Time-based one-time passwords for MFA
- **TLS 1.3**: Encrypted communication
- **mTLS**: Mutual TLS for service-to-service authentication
- **Argon2id**: Password hashing
- **AES-256-GCM**: Symmetric encryption
- **RSA-4096**: Asymmetric encryption for key backup

## Components and Interfaces

### Wallet Manager Service

#### API Endpoints

```
POST   /api/v1/wallets
GET    /api/v1/wallets
GET    /api/v1/wallets/{id}
PATCH  /api/v1/wallets/{id}
DELETE /api/v1/wallets/{id}
POST   /api/v1/wallets/{id}/addresses
GET    /api/v1/wallets/{id}/addresses
GET    /api/v1/wallets/{id}/balance
POST   /api/v1/wallets/{id}/rebalance
```

#### Key Data Structures

```go
type Wallet struct {
    ID              string
    Name            string
    Type            WalletType // HOT, COLD, WARM
    Blockchain      string
    MultiSigConfig  *MultiSigConfig
    CreatedAt       time.Time
    UpdatedAt       time.Time
    Status          WalletStatus // ACTIVE, ARCHIVED, FROZEN
}

type MultiSigConfig struct {
    RequiredSignatures int // M
    TotalSigners       int // N
    SignerPublicKeys   []string
    ScriptType         string // P2SH, P2WSH, etc.
}

type Address struct {
    ID              string
    WalletID        string
    Address         string
    DerivationPath  string
    Type            AddressType // DEPOSIT, CHANGE, INTERNAL
    CreatedAt       time.Time
    UsedAt          *time.Time
}
```

### Transaction Service

#### API Endpoints

```
POST   /api/v1/transactions
GET    /api/v1/transactions
GET    /api/v1/transactions/{id}
POST   /api/v1/transactions/{id}/submit
POST   /api/v1/transactions/{id}/cancel
POST   /api/v1/transactions/{id}/bump-fee
GET    /api/v1/transactions/{id}/status
```

#### Key Data Structures

```go
type Transaction struct {
    ID                string
    WalletID          string
    Type              TxType // WITHDRAWAL, DEPOSIT, INTERNAL_TRANSFER
    Blockchain        string
    FromAddress       string
    ToAddress         string
    Amount            decimal.Decimal
    Fee               decimal.Decimal
    Status            TxStatus
    RiskScore         float64
    ApprovalWorkflow  *ApprovalWorkflow
    SignedTx          []byte
    TxHash            string
    Confirmations     int
    CreatedAt         time.Time
    SubmittedAt       *time.Time
    ConfirmedAt       *time.Time
}

type TxStatus string

const (
    TxStatusPending     TxStatus = "PENDING"
    TxStatusApproving   TxStatus = "APPROVING"
    TxStatusApproved    TxStatus = "APPROVED"
    TxStatusSigning     TxStatus = "SIGNING"
    TxStatusSigned      TxStatus = "SIGNED"
    TxStatusSubmitted   TxStatus = "SUBMITTED"
    TxStatusConfirmed   TxStatus = "CONFIRMED"
    TxStatusFailed      TxStatus = "FAILED"
    TxStatusCancelled   TxStatus = "CANCELLED"
)
```

### Signing Service

#### API Endpoints

```
POST   /api/v1/sign/transaction
POST   /api/v1/sign/message
POST   /api/v1/sign/proof-of-reserves
GET    /api/v1/sign/health
```

#### Key Data Structures

```go
type SignRequest struct {
    TransactionID   string
    UnsignedTx      []byte
    KeyID           string
    SignatureType   SignatureType // ECDSA, EDDSA, SCHNORR
    Blockchain      string
}

type SignResponse struct {
    TransactionID   string
    Signature       []byte
    PublicKey       []byte
    SignedAt        time.Time
}

type MPCSignRequest struct {
    TransactionID   string
    UnsignedTx      []byte
    KeyShareIDs     []string
    Threshold       int
    Timeout         time.Duration
}
```

### Approval Service

#### API Endpoints

```
POST   /api/v1/approvals
GET    /api/v1/approvals
GET    /api/v1/approvals/{id}
POST   /api/v1/approvals/{id}/approve
POST   /api/v1/approvals/{id}/reject
GET    /api/v1/approvals/pending
```

#### Key Data Structures

```go
type ApprovalWorkflow struct {
    ID                  string
    TransactionID       string
    RequiredApprovals   int
    ReceivedApprovals   []Approval
    Status              ApprovalStatus
    Policy              ApprovalPolicy
    ExpiresAt           time.Time
    CreatedAt           time.Time
}

type Approval struct {
    ApproverID      string
    ApproverRole    string
    Decision        Decision // APPROVED, REJECTED
    Reason          string
    ApprovedAt      time.Time
    IPAddress       string
    UserAgent       string
}

type ApprovalPolicy struct {
    MinApprovals        int
    RequiredRoles       []string
    TimeWindow          time.Duration
    SeparationOfDuties  bool
}
```

### Key Manager Service

#### API Endpoints

```
POST   /api/v1/keys/generate
POST   /api/v1/keys/derive
POST   /api/v1/keys/rotate
POST   /api/v1/keys/backup
POST   /api/v1/keys/recover
GET    /api/v1/keys/{id}/public-key
```

#### Key Data Structures

```go
type MasterKey struct {
    ID              string
    HSMID           string
    Blockchain      string
    CreatedAt       time.Time
    RotatedAt       *time.Time
    BackupStatus    BackupStatus
}

type DerivedKey struct {
    ID              string
    MasterKeyID     string
    DerivationPath  string // m/44'/0'/0'/0/0
    PublicKey       []byte
    Address         string
    CreatedAt       time.Time
}

type KeyRotation struct {
    ID              string
    OldKeyID        string
    NewKeyID        string
    Status          RotationStatus
    StartedAt       time.Time
    CompletedAt     *time.Time
}
```

## Data Models

### Database Schema

#### Wallets Table
```sql
CREATE TABLE wallets (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    type VARCHAR(20) NOT NULL CHECK (type IN ('HOT', 'COLD', 'WARM')),
    blockchain VARCHAR(50) NOT NULL,
    multisig_config JSONB,
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    created_by UUID NOT NULL REFERENCES users(id),
    CONSTRAINT valid_multisig CHECK (
        multisig_config IS NULL OR 
        (multisig_config->>'required_signatures')::int <= (multisig_config->>'total_signers')::int
    )
);

CREATE INDEX idx_wallets_type ON wallets(type);
CREATE INDEX idx_wallets_blockchain ON wallets(blockchain);
CREATE INDEX idx_wallets_status ON wallets(status);
```

#### Addresses Table
```sql
CREATE TABLE addresses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID NOT NULL REFERENCES wallets(id) ON DELETE CASCADE,
    address VARCHAR(255) NOT NULL,
    derivation_path VARCHAR(255) NOT NULL,
    type VARCHAR(20) NOT NULL CHECK (type IN ('DEPOSIT', 'CHANGE', 'INTERNAL')),
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    used_at TIMESTAMP,
    UNIQUE(wallet_id, derivation_path),
    UNIQUE(address)
);

CREATE INDEX idx_addresses_wallet_id ON addresses(wallet_id);
CREATE INDEX idx_addresses_address ON addresses(address);
CREATE INDEX idx_addresses_used_at ON addresses(used_at) WHERE used_at IS NULL;
```

#### Transactions Table
```sql
CREATE TABLE transactions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    wallet_id UUID NOT NULL REFERENCES wallets(id),
    type VARCHAR(30) NOT NULL CHECK (type IN ('WITHDRAWAL', 'DEPOSIT', 'INTERNAL_TRANSFER', 'REBALANCE')),
    blockchain VARCHAR(50) NOT NULL,
    from_address VARCHAR(255) NOT NULL,
    to_address VARCHAR(255) NOT NULL,
    amount NUMERIC(36, 18) NOT NULL CHECK (amount > 0),
    fee NUMERIC(36, 18),
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    risk_score NUMERIC(5, 2) CHECK (risk_score >= 0 AND risk_score <= 100),
    signed_tx BYTEA,
    tx_hash VARCHAR(255),
    confirmations INT DEFAULT 0,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    submitted_at TIMESTAMP,
    confirmed_at TIMESTAMP,
    created_by UUID NOT NULL REFERENCES users(id),
    CONSTRAINT valid_status_progression CHECK (
        (status = 'PENDING' AND submitted_at IS NULL) OR
        (status IN ('SUBMITTED', 'CONFIRMED') AND submitted_at IS NOT NULL)
    )
);

CREATE INDEX idx_transactions_wallet_id ON transactions(wallet_id);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_tx_hash ON transactions(tx_hash);
CREATE INDEX idx_transactions_created_at ON transactions(created_at DESC);
CREATE INDEX idx_transactions_to_address ON transactions(to_address);
```

#### Approval Workflows Table
```sql
CREATE TABLE approval_workflows (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    transaction_id UUID NOT NULL REFERENCES transactions(id) ON DELETE CASCADE,
    required_approvals INT NOT NULL CHECK (required_approvals > 0),
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    policy JSONB NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    completed_at TIMESTAMP,
    CONSTRAINT valid_expiry CHECK (expires_at > created_at)
);

CREATE INDEX idx_approval_workflows_transaction_id ON approval_workflows(transaction_id);
CREATE INDEX idx_approval_workflows_status ON approval_workflows(status);
CREATE INDEX idx_approval_workflows_expires_at ON approval_workflows(expires_at) WHERE status = 'PENDING';
```

#### Approvals Table
```sql
CREATE TABLE approvals (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id UUID NOT NULL REFERENCES approval_workflows(id) ON DELETE CASCADE,
    approver_id UUID NOT NULL REFERENCES users(id),
    approver_role VARCHAR(50) NOT NULL,
    decision VARCHAR(20) NOT NULL CHECK (decision IN ('APPROVED', 'REJECTED')),
    reason TEXT,
    approved_at TIMESTAMP NOT NULL DEFAULT NOW(),
    ip_address INET NOT NULL,
    user_agent TEXT,
    UNIQUE(workflow_id, approver_id)
);

CREATE INDEX idx_approvals_workflow_id ON approvals(workflow_id);
CREATE INDEX idx_approvals_approver_id ON approvals(approver_id);
```

#### Audit Logs Table
```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    event_type VARCHAR(100) NOT NULL,
    actor_id UUID REFERENCES users(id),
    actor_type VARCHAR(50) NOT NULL, -- USER, SERVICE, SYSTEM
    resource_type VARCHAR(50) NOT NULL,
    resource_id UUID,
    action VARCHAR(50) NOT NULL,
    status VARCHAR(20) NOT NULL,
    details JSONB,
    ip_address INET,
    user_agent TEXT,
    previous_hash VARCHAR(64),
    current_hash VARCHAR(64) NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_event_type ON audit_logs(event_type);
CREATE INDEX idx_audit_logs_actor_id ON audit_logs(actor_id);
CREATE INDEX idx_audit_logs_resource_type_id ON audit_logs(resource_type, resource_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at DESC);
CREATE INDEX idx_audit_logs_current_hash ON audit_logs(current_hash);
```

#### Master Keys Table
```sql
CREATE TABLE master_keys (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    hsm_id VARCHAR(255) NOT NULL,
    blockchain VARCHAR(50) NOT NULL,
    public_key BYTEA NOT NULL,
    backup_status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    rotated_at TIMESTAMP,
    next_key_id UUID REFERENCES master_keys(id)
);

CREATE INDEX idx_master_keys_blockchain ON master_keys(blockchain);
CREATE INDEX idx_master_keys_hsm_id ON master_keys(hsm_id);
```

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    totp_secret VARCHAR(255),
    roles TEXT[] NOT NULL DEFAULT '{}',
    status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE',
    failed_login_attempts INT DEFAULT 0,
    locked_until TIMESTAMP,
    last_login_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status);
```

#### Address Whitelist Table
```sql
CREATE TABLE address_whitelist (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    address VARCHAR(255) NOT NULL,
    blockchain VARCHAR(50) NOT NULL,
    label VARCHAR(255),
    added_by UUID NOT NULL REFERENCES users(id),
    approved_by UUID[] NOT NULL DEFAULT '{}',
    status VARCHAR(20) NOT NULL DEFAULT 'PENDING',
    active_at TIMESTAMP,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    UNIQUE(address, blockchain)
);

CREATE INDEX idx_address_whitelist_address ON address_whitelist(address);
CREATE INDEX idx_address_whitelist_status ON address_whitelist(status);
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system-essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Multi-signature threshold enforcement
*For any* multi-signature wallet with M-of-N configuration, any transaction must collect exactly M valid signatures before execution, and any attempt with fewer than M signatures must be rejected.
**Validates: Requirements 1.1, 1.2**

### Property 2: Key material never exposed
*For any* cryptographic operation involving private keys, the private key material must never appear in system logs, memory dumps, or API responses.
**Validates: Requirements 2.1, 2.3**

### Property 3: HSM operation isolation
*For any* signing operation, the cryptographic computation must execute entirely within the HSM boundary, with only the signature result crossing the HSM boundary.
**Validates: Requirements 2.2, 2.6**

### Property 4: Cold wallet manual approval requirement
*For any* transaction from a cold wallet, the transaction must require manual approval and cannot be processed automatically regardless of amount or velocity.
**Validates: Requirements 3.1**

### Property 5: Hot wallet velocity enforcement
*For any* hot wallet transaction exceeding configured velocity limits (per-transaction, hourly, or daily), the transaction must be routed to manual approval workflow.
**Validates: Requirements 3.3, 3.5**

### Property 6: Audit log immutability
*For any* audit log entry, once written, the entry must be cryptographically linked to previous entries via hash chain, making tampering detectable.
**Validates: Requirements 4.2, 4.5**

### Property 7: Audit log completeness
*For any* security-sensitive operation (wallet creation, transaction signing, approval, key rotation), an audit log entry must be created before the operation completes.
**Validates: Requirements 4.1, 4.3**

### Property 8: Approval workflow routing
*For any* transaction, the system must route it through the approval workflow corresponding to its risk score and value, with higher-risk transactions requiring more approvals.
**Validates: Requirements 5.1, 5.6**

### Property 9: Approval rejection halts processing
*For any* transaction receiving a rejection from any required approver, the transaction must immediately transition to rejected state and not proceed to signing.
**Validates: Requirements 5.4**

### Property 10: MPC threshold signature generation
*For any* MPC signing operation with threshold T, the signature must be successfully generated if at least T signer nodes participate, and must fail if fewer than T nodes participate.
**Validates: Requirements 6.1, 6.3, 6.5**

### Property 11: MPC key share isolation
*For any* MPC key generation, no single signer node must possess sufficient information to reconstruct the complete private key.
**Validates: Requirements 6.4**

### Property 12: Blockchain transaction format validation
*For any* blockchain transaction, the transaction format must conform to the blockchain-specific rules (signature algorithm, address format, transaction structure) before signing.
**Validates: Requirements 7.4, 7.5, 7.6**

### Property 13: Role-based permission enforcement
*For any* user operation, the system must verify the user possesses the required role permission before executing the operation.
**Validates: Requirements 8.2, 8.3**

### Property 14: Multi-factor authentication requirement
*For any* user authentication attempt, the system must require both password and TOTP verification before granting access.
**Validates: Requirements 8.1**

### Property 15: Key rotation maintains access
*For any* key rotation operation, all data encrypted or signed with the old key must remain accessible after rotation completes.
**Validates: Requirements 9.3, 9.6**

### Property 16: Key backup threshold encryption
*For any* key backup, the backup must be encrypted such that M-of-N recovery key shares are required for decryption.
**Validates: Requirements 9.2, 9.5**

### Property 17: Proof of reserves cryptographic validity
*For any* proof of reserves, the cryptographic signatures must be verifiable against the claimed addresses using only public information.
**Validates: Requirements 10.1, 10.3**

### Property 18: Proof of reserves privacy preservation
*For any* proof of reserves using merkle trees, individual account holders must be able to verify their inclusion without learning information about other accounts.
**Validates: Requirements 10.2, 10.4**

### Property 19: Service failover maintains availability
*For any* critical service component failure, the system must failover to redundant components within 5 seconds without data loss.
**Validates: Requirements 11.1**

### Property 20: Transaction processing throughput
*For any* one-hour period under normal operation, the system must successfully process at least 1000 transactions.
**Validates: Requirements 11.2**

### Property 21: Compromised node isolation
*For any* signer node detected as compromised, the system must isolate the node and redistribute signing responsibilities without exposing key material.
**Validates: Requirements 12.2**

### Property 22: Withdrawal delay enforcement
*For any* withdrawal request, the system must enforce the configured delay period before processing, and must allow cancellation during the delay window.
**Validates: Requirements 13.1, 13.2, 13.3**

### Property 23: Withdrawal cancellation effectiveness
*For any* withdrawal cancelled during the delay period, the assets must remain in the source wallet and the withdrawal must not be processed.
**Validates: Requirements 13.4**

### Property 24: Compliance report completeness
*For any* reporting period, the generated compliance report must include all transactions, wallet balances, and audit logs from that period.
**Validates: Requirements 14.1, 14.5**

### Property 25: Compliance report authenticity
*For any* compliance report, the report must include a cryptographic signature that proves the report was generated by the system and has not been modified.
**Validates: Requirements 14.3**

### Property 26: Hot wallet rebalancing bounds
*For any* rebalancing operation, the hot wallet balance after rebalancing must be between 5% and 20% of total assets.
**Validates: Requirements 16.5**

### Property 27: Risk score calculation consistency
*For any* transaction, the risk score must be deterministically calculated from transaction attributes (amount, destination, user behavior, patterns) and produce the same score for identical inputs.
**Validates: Requirements 17.1**

### Property 28: High-risk transaction additional approval
*For any* transaction with risk score exceeding the high-risk threshold, the transaction must require additional approval levels beyond the base requirement.
**Validates: Requirements 17.2**

### Property 29: Sanctions list blocking
*For any* transaction where the destination address appears on a sanctions list (OFAC, UN, EU), the transaction must be immediately blocked.
**Validates: Requirements 29.2**

### Property 30: Address whitelist enforcement
*For any* wallet with whitelisting enabled, all withdrawal transactions must target only whitelisted addresses, and transactions to non-whitelisted addresses must be rejected.
**Validates: Requirements 20.1, 20.6**

### Property 31: Whitelist activation delay
*For any* address added to the whitelist, the address must not be usable for withdrawals until after the cooling-off period expires.
**Validates: Requirements 20.2**

### Property 32: Balance reconciliation detection
*For any* reconciliation run, if the on-chain balance differs from the internal ledger balance, the system must generate an alert with variance details.
**Validates: Requirements 21.2**

### Property 33: Blockchain node health failover
*For any* blockchain node becoming unhealthy (out of sync, unresponsive), the system must automatically failover to backup nodes.
**Validates: Requirements 22.2**

### Property 34: Travel rule data collection
*For any* transfer exceeding the travel rule threshold, the system must collect and store complete originator and beneficiary information before processing.
**Validates: Requirements 23.1, 23.2, 23.4**

### Property 35: Notification delivery timeliness
*For any* deposit confirmation or withdrawal initiation, the system must send notification to the wallet owner within 30 seconds.
**Validates: Requirements 26.1, 26.2**

### Property 36: Backup encryption threshold requirement
*For any* system backup, the backup data must be encrypted using threshold encryption requiring M-of-N key shares for decryption.
**Validates: Requirements 28.1**

### Property 37: Rate limiting enforcement
*For any* API user or IP address, when the request rate exceeds configured limits, subsequent requests must be rejected with HTTP 429 status.
**Validates: Requirements 30.1, 30.2**

## Error Handling

### Error Categories

#### Transient Errors
- Network timeouts
- Temporary HSM unavailability
- Database connection failures
- Blockchain node synchronization lag

**Handling Strategy**: Automatic retry with exponential backoff (max 3 attempts), circuit breaker pattern to prevent cascade failures.

#### Permanent Errors
- Invalid transaction format
- Insufficient wallet balance
- Failed signature verification
- Policy violation (sanctions, whitelist)

**Handling Strategy**: Immediate rejection with detailed error message, audit log entry, user notification.

#### Security Errors
- Authentication failure
- Authorization violation
- Suspected key compromise
- Audit log tampering detected

**Handling Strategy**: Immediate operation halt, security alert, account lockout, incident response workflow activation.

### Error Response Format

```json
{
  "error": {
    "code": "INSUFFICIENT_APPROVALS",
    "message": "Transaction requires 3 approvals but only 2 received",
    "details": {
      "required": 3,
      "received": 2,
      "transaction_id": "tx_123456"
    },
    "timestamp": "2025-12-07T10:30:00Z",
    "request_id": "req_789012"
  }
}
```

### HSM Failure Handling

1. **Primary HSM Failure**: Automatic failover to secondary HSM within 2 seconds
2. **All HSMs Unavailable**: Queue signing operations, alert operators, prevent new transaction creation
3. **HSM Performance Degradation**: Load balancing across available HSMs, scale horizontally if possible
4. **HSM Key Corruption**: Restore from encrypted backup, verify key integrity before resuming operations

### MPC Signer Node Failure

1. **Single Node Failure**: Continue operations if remaining nodes meet threshold
2. **Below Threshold**: Queue signing operations, alert operators, initiate node recovery
3. **Node Compromise Detected**: Isolate node, redistribute key shares, initiate key rotation
4. **Network Partition**: Detect partition, prevent split-brain, wait for partition resolution

### Database Failure Handling

1. **Primary Database Failure**: Automatic failover to read replica promoted to primary
2. **Connection Pool Exhaustion**: Queue requests, scale connection pool, alert operators
3. **Data Corruption Detected**: Restore from backup, verify data integrity, replay transaction log
4. **Replication Lag**: Route read queries to primary if lag exceeds threshold

### Blockchain Node Failure

1. **Node Out of Sync**: Failover to synchronized backup node
2. **All Nodes Unavailable**: Queue transactions, alert operators, prevent balance queries
3. **Fork Detected**: Wait for consensus, verify transaction confirmations on canonical chain
4. **RPC Timeout**: Retry with exponential backoff, failover to alternate node

## Testing Strategy

### Unit Testing

The system will use comprehensive unit testing to verify individual components and functions:

- **Framework**: Go testing package, JUnit (Java), pytest (Python), Google Test (C++)
- **Coverage Target**: Minimum 80% code coverage for all services
- **Focus Areas**:
  - Transaction validation logic
  - Cryptographic operations (signature verification, key derivation)
  - Approval workflow state transitions
  - Risk scoring calculations
  - Address validation and formatting
  - Error handling paths

**Example Unit Tests**:
- Test multi-sig configuration validation (2-of-3 to 7-of-10)
- Test transaction status state machine transitions
- Test BIP32/BIP44 key derivation path parsing
- Test audit log hash chain verification
- Test rate limiting token bucket algorithm
- Test sanctions list matching logic

### Property-Based Testing

The system will use property-based testing to verify universal properties across all inputs:

- **Framework**: 
  - **Go**: gopter (https://github.com/leanovate/gopter)
  - **Python**: Hypothesis (https://hypothesis.readthedocs.io/)
  - **Java**: jqwik (https://jqwik.net/)
  - **C++**: RapidCheck (https://github.com/emil-e/rapidcheck)

- **Configuration**: Each property test must run minimum 100 iterations
- **Tagging**: Each property-based test must include a comment with format: `// Feature: custody-key-management, Property {number}: {property_text}`

**Property Test Examples**:
- Property 1: Multi-signature threshold enforcement - Generate random M-of-N configurations and verify threshold is enforced
- Property 6: Audit log immutability - Generate random operation sequences and verify hash chain integrity
- Property 10: MPC threshold signature - Generate random signer node availability scenarios and verify threshold behavior
- Property 27: Risk score consistency - Generate random transactions and verify deterministic risk scoring

### Integration Testing

- **Service Integration**: Test inter-service communication and data flow
- **Database Integration**: Test transaction handling, rollback, and consistency
- **HSM Integration**: Test PKCS#11 interface with SoftHSM in test environment
- **Blockchain Integration**: Test against local blockchain nodes (regtest/testnet)

### End-to-End Testing

- **User Workflows**: Complete transaction flows from creation to confirmation
- **Approval Workflows**: Multi-party approval scenarios with various configurations
- **Failure Scenarios**: Simulate component failures and verify recovery
- **Performance Testing**: Load testing to verify throughput and latency requirements

### Security Testing

- **Penetration Testing**: Quarterly automated and manual penetration tests
- **Vulnerability Scanning**: Weekly automated scans for known CVEs
- **Fuzzing**: Continuous fuzzing of API endpoints and transaction parsers
- **Compliance Testing**: Verify FIPS 140-2, SOC 2, ISO 27001 requirements

## Performance Considerations

### Throughput Requirements
- **Transaction Processing**: 1000+ transactions per hour (0.28 TPS minimum)
- **Approval Processing**: 2 seconds average per approval validation
- **HSM Operations**: 1 second maximum per cryptographic operation
- **MPC Signing**: 10 seconds maximum per threshold signature
- **Risk Scoring**: 500 milliseconds maximum per transaction
- **Sanctions Screening**: 200 milliseconds maximum per check

### Latency Requirements
- **API Response Time**: 95th percentile < 500ms for read operations
- **Transaction Creation**: < 1 second for validation and persistence
- **Wallet Balance Query**: < 200ms with caching
- **Audit Log Query**: < 2 seconds for filtered queries

### Scalability Strategy
- **Horizontal Scaling**: Stateless services (Transaction, Approval, Wallet Manager) scale horizontally
- **Database Sharding**: Shard by wallet_id for transaction and audit log tables
- **Caching**: Redis for wallet balances, user sessions, rate limiting
- **Read Replicas**: PostgreSQL read replicas for reporting and analytics queries
- **Message Queue**: Use message queue (RabbitMQ/Kafka) for asynchronous operations

### Resource Optimization
- **Connection Pooling**: Database and HSM connection pools with configurable limits
- **Batch Processing**: Batch blockchain queries and transaction broadcasts
- **Lazy Loading**: Load wallet addresses and transaction history on demand
- **Data Archival**: Archive old transactions and audit logs to cold storage after 1 year

## Security Considerations

### Defense in Depth Layers

1. **Network Security**
   - TLS 1.3 for all external communication
   - mTLS for service-to-service communication
   - Network segmentation with firewall rules
   - DDoS protection at edge layer

2. **Application Security**
   - Input validation and sanitization
   - SQL injection prevention (parameterized queries)
   - XSS prevention (output encoding)
   - CSRF protection (tokens)
   - Rate limiting and throttling

3. **Authentication & Authorization**
   - Multi-factor authentication (password + TOTP)
   - Role-based access control (RBAC)
   - Separation of duties enforcement
   - Session management with secure cookies
   - Account lockout after failed attempts

4. **Data Security**
   - Encryption at rest (AES-256-GCM)
   - Encryption in transit (TLS 1.3)
   - Key management via HSM and Vault
   - Secure key backup with threshold encryption
   - Data masking in logs and UI

5. **Cryptographic Security**
   - FIPS 140-2 Level 3 certified HSMs
   - Approved algorithms (ECDSA, EdDSA, AES-256, RSA-4096)
   - Secure random number generation
   - Key rotation procedures
   - No private keys in memory or logs

6. **Operational Security**
   - Comprehensive audit logging
   - Security monitoring and alerting
   - Incident response procedures
   - Regular security assessments
   - Vulnerability management

### Threat Model

#### Threats Mitigated
- **External Attacker**: Network-based attacks, API abuse, DDoS
- **Compromised User Account**: MFA, approval workflows, audit logging
- **Insider Threat**: Separation of duties, audit logging, approval requirements
- **Compromised Service**: Service isolation, mTLS, least privilege
- **Compromised Signer Node**: MPC threshold signatures, node isolation
- **HSM Failure**: Redundant HSMs, encrypted backups
- **Database Compromise**: Encryption at rest, access controls, audit logging

#### Residual Risks
- **Catastrophic HSM Failure**: All HSMs destroyed simultaneously (mitigated by geographically distributed HSMs)
- **Threshold Collusion**: M-of-N parties collude to steal keys (mitigated by careful party selection and monitoring)
- **Zero-Day Vulnerabilities**: Unknown vulnerabilities in dependencies (mitigated by defense in depth, monitoring)
- **Social Engineering**: Attackers manipulate authorized users (mitigated by approval workflows, audit logging)

## Deployment Architecture

### Production Environment

```
┌─────────────────────────────────────────────────────────────┐
│                         Load Balancer                        │
│                    (AWS ALB / CloudFlare)                    │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Kubernetes Cluster                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   API GW     │  │   Auth Svc   │  │  Wallet Svc  │      │
│  │  (3 replicas)│  │  (3 replicas)│  │  (3 replicas)│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Tx Svc     │  │ Approval Svc │  │  Signing Svc │      │
│  │  (5 replicas)│  │  (3 replicas)│  │  (3 replicas)│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   MPC Svc    │  │ Compliance   │  │  Risk Engine │      │
│  │  (5 replicas)│  │  (2 replicas)│  │  (3 replicas)│      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │ TimescaleDB  │  │    Redis     │      │
│  │   Primary    │  │   Metrics    │  │    Cluster   │      │
│  │  + Replicas  │  │              │  │  (3 nodes)   │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   External Services                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  HSM Cluster │  │  Blockchain  │  │   Backup     │      │
│  │  (3 devices) │  │    Nodes     │  │   Storage    │      │
│  │  Geo-Distrib │  │              │  │  (S3/GCS)    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### High Availability Configuration

- **Multi-Region Deployment**: Active-active in 2 regions, active-passive in 3rd region
- **Database Replication**: Synchronous replication within region, asynchronous cross-region
- **HSM Distribution**: HSMs in 3 geographically separated data centers
- **Blockchain Nodes**: Multiple nodes per blockchain in different regions
- **Backup Strategy**: Hourly incremental, daily full, stored in 3 regions

### Disaster Recovery

- **RTO (Recovery Time Objective)**: 4 hours
- **RPO (Recovery Point Objective)**: 1 hour
- **Backup Retention**: 90 days online, 7 years archived
- **Recovery Procedures**: Documented runbooks, quarterly DR drills
- **Failover Testing**: Monthly automated failover tests

## Monitoring and Observability

### Metrics Collection

- **System Metrics**: CPU, memory, disk, network per service
- **Application Metrics**: Request rate, error rate, latency (RED method)
- **Business Metrics**: Transactions processed, approval times, wallet balances
- **Security Metrics**: Failed auth attempts, suspicious transactions, policy violations

### Logging Strategy

- **Structured Logging**: JSON format with consistent fields
- **Log Levels**: DEBUG, INFO, WARN, ERROR, FATAL
- **Centralized Logging**: ELK stack for aggregation and search
- **Log Retention**: 90 days in hot storage, 2 years in cold storage
- **Sensitive Data**: Redact private keys, passwords, PII from logs

### Alerting

- **Critical Alerts**: HSM failure, database failure, security breach (PagerDuty, SMS)
- **High Priority**: Service degradation, high error rate, approval delays (Email, Slack)
- **Medium Priority**: Performance degradation, capacity warnings (Email)
- **Alert Fatigue Prevention**: Alert aggregation, intelligent routing, on-call rotation

### Distributed Tracing

- **Framework**: Jaeger for distributed tracing
- **Trace Context**: Propagate trace IDs across service boundaries
- **Sampling**: 100% for errors, 10% for successful requests
- **Retention**: 7 days for detailed traces

## Compliance and Regulatory

### SOC 2 Type II Compliance

- **Security**: Access controls, encryption, monitoring
- **Availability**: 99.99% uptime, redundancy, disaster recovery
- **Processing Integrity**: Transaction validation, approval workflows
- **Confidentiality**: Data encryption, access controls, audit logging
- **Privacy**: PII protection, data retention, user consent

### ISO 27001 Compliance

- **Information Security Management System (ISMS)**: Documented policies and procedures
- **Risk Assessment**: Regular risk assessments and mitigation plans
- **Access Control**: RBAC, MFA, separation of duties
- **Cryptography**: Key management, approved algorithms
- **Incident Management**: Detection, response, recovery procedures

### FIPS 140-2 Level 3 Compliance

- **Cryptographic Module**: FIPS-certified HSMs for all key operations
- **Approved Algorithms**: ECDSA, EdDSA, AES-256, SHA-256, RSA-4096
- **Key Management**: Secure key generation, storage, and destruction
- **Physical Security**: Tamper-evident HSM hardware
- **Operator Authentication**: Multi-factor authentication for HSM access

### FATF Travel Rule Compliance

- **Threshold**: Collect data for transfers > $1000 USD equivalent
- **Data Collection**: Originator and beneficiary information
- **Data Transmission**: Secure messaging between VASPs
- **Data Retention**: Minimum 5 years
- **Jurisdiction-Specific**: Apply local thresholds and requirements

## Future Enhancements

### Phase 2 Features
- **Smart Contract Custody**: Support for multi-sig smart contracts on Ethereum
- **DeFi Integration**: Automated yield farming and liquidity provision
- **NFT Custody**: Specialized handling for ERC-721 and ERC-1155 tokens
- **Cross-Chain Bridges**: Secure asset transfers between blockchains

### Phase 3 Features
- **Quantum-Resistant Cryptography**: Prepare for post-quantum threat landscape
- **AI-Powered Risk Scoring**: Machine learning models for fraud detection
- **Decentralized Identity**: Integration with DID standards
- **Regulatory Automation**: Automated compliance reporting for multiple jurisdictions

### Scalability Roadmap
- **Year 1**: 1,000 TPS, 10,000 wallets
- **Year 2**: 10,000 TPS, 100,000 wallets
- **Year 3**: 100,000 TPS, 1,000,000 wallets

