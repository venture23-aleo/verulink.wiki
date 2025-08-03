Welcome to the verulink wiki!
I'll analyze the attestor service architecture and provide you with detailed flow information. Let me examine the attestor folder structure and components.

Ran tool
Read file: attestor/compose.yaml
Ran tool
Ran tool
Read file: attestor/chainService/main.go
Read file: attestor/signingService/main.go
Read file: attestor/chainService/config.yaml
Read file: attestor/signingService/config.yaml
Ran tool
Read file: attestor/chainService/relay/relays.go
Ran tool
Read file: attestor/chainService/chain/types.go
Ran tool
Read file: attestor/chainService/relay/collector/collector.go
Ran tool
Read file: attestor/chainService/relay/signer/sign.go
Ran tool
Read file: attestor/chainService/relay/address_screener/screen.go
Read file: docs/attestor_architecture_overview.md
Now let me examine the chain-specific implementations to understand the complete flow:

Ran tool
Ran tool
Based on my analysis of the attestor service architecture, here's a comprehensive overview of the **Attestor Service Architecture and Data Flow**:

## 🏗️ **Attestor Service Architecture Overview**

The attestor service is a critical component of the Verulink bridge system that validates and signs cross-chain packet transfers. It's designed as a **two-service architecture** for security and operational flexibility.

### **Core Components**

#### **1. ChainService** (Main Orchestrator)
- **Purpose**: Manages packet processing from all source chains
- **Language**: Go
- **Key Responsibilities**:
  - Packet collection from blockchain networks
  - Address screening and validation
  - Hash computation for target chains
  - Signature coordination with SigningService
  - Database submission for user collection
  - Retry mechanisms for failed operations

#### **2. SigningService** (Secure Signing)
- **Purpose**: Handles cryptographic signing operations
- **Language**: Go + Rust (for Aleo-specific operations)
- **Key Responsibilities**:
  - Hash computation and signing
  - Wallet key management
  - Network-based signing API
  - Chain-specific signing logic

---

## 🔄 **Detailed Data Flow Process**

### **Phase 1: Packet Collection & Validation**

```mermaid
graph TD
    A[Blockchain Networks] --> B[ChainService]
    B --> C[Packet Feeders]
    C --> D[Address Screening]
    D --> E[White/Black List Check]
    E --> F[Packet Validation]
    F --> G[Hash Computation]
    G --> H[SigningService]
    H --> I[Signature Generation]
    I --> J[Database Submission]
```

#### **Step-by-Step Flow:**

1. **Packet Collection** (`FeedPacket`)
   - ChainService monitors multiple chains (Ethereum, Base, Aleo)
   - Uses chain-specific clients to fetch bridge events
   - Implements retry mechanisms for failed fetches
   - Maintains sequence number tracking

2. **Address Screening** (`Screen`)
   - Sends packet addresses to screening service
   - Checks against whitelist/blacklist databases
   - Returns `isWhite` status for each packet
   - Stores screening results in local database

3. **Hash Computation**
   - Computes chain-specific hashes (Keccak256 for EVM, BHP256 for Aleo)
   - Combines packet hash with screening status
   - Prepares data for signing service

### **Phase 2: Signing & Submission**

```mermaid
graph TD
    A[Validated Packet] --> B[Hash Computation]
    B --> C[SigningService Request]
    C --> D[Chain-Specific Signing]
    D --> E[Signature Response]
    E --> F[Database Submission]
    F --> G[User Collection]
```

#### **Signing Process:**

1. **SigningService Communication**
   - HTTP-based API calls to SigningService
   - mTLS authentication for security
   - Chain-specific signing logic
   - Signature verification

2. **Database Submission** (`SendToCollector`)
   - Submits packet hash, signature, and metadata
   - Implements retry mechanisms
   - Tracks submission status
   - Handles network failures

### **Phase 3: Error Handling & Recovery**

```mermaid
graph TD
    A[Failed Operations] --> B[Retry Queue]
    B --> C[Exponential Backoff]
    C --> D[Re-attempt Processing]
    D --> E[Success/Failure Check]
    E --> F[Database Update]
    F --> G[Metrics Collection]
```

#### **Recovery Mechanisms:**

1. **Missed Packet Recovery**
   - Regular polling of database for missed packets
   - Verification against blockchain data
   - Reprocessing of failed packets
   - Sequence number validation

2. **Health Monitoring**
   - Service health checks
   - Metrics collection (Prometheus)
   - Logging and monitoring
   - Alert mechanisms

---

## 🔧 **Technical Architecture Details**

### **Service Communication**

```yaml
# Docker Compose Configuration
services:
  chainservice:
    depends_on: [signingservice]
    volumes:
      - ./chain_config.yaml:/configs/config.yaml
      - ./.mtls:/configs/.mtls
    environment:
      - DB_PATH=/db
      - LOG_PATH=/log
      
  signingservice:
    expose: ["8080"]
    volumes:
      - ./sign_config.yaml:/configs/config.yaml
      - ./secrets.yaml:/configs/keys.yaml
```

### **Configuration Management**

#### **ChainService Config**:
```yaml
chains:
  - name: ethereum
    chain_id: 111550639260264
    chain_type: evm
    wallet_address: <address>
    bridge_contract: 0x52985628b263481360437715e701517B7DB7aE1a
    node_url: https://1rpc.io/holesky
    
signing_service:
  host: signingservice
  port: 8080
  endpoint: "/sign"
  scheme: "http"
```

#### **SigningService Config**:
```yaml
chains:
  - name: aleo
    chain_type: aleo
    chain_id: 6694886634403
  - name: ethereum
    chain_type: evm
    chain_id: 111550639260264
```

### **Security Features**

1. **mTLS Authentication**
   - Certificate-based service authentication
   - Encrypted communication channels
   - Certificate rotation support

2. **Address Screening**
   - Real-time address validation
   - Whitelist/blacklist checking
   - Chain analysis integration

3. **Key Management**
   - Secure key storage
   - Network isolation for signing service
   - Access control mechanisms

---

## 📊 **Monitoring & Metrics**

### **Prometheus Metrics**
- Packet processing rates
- Error rates and types
- Service health status
- Chain-specific metrics
- Database operation metrics

### **Logging**
- Structured JSON logging
- Chain-specific log levels
- Error tracking and correlation
- Performance monitoring

---

## �� **Operational Flow Summary**

1. **Initialization**: Services start with configuration and establish connections
2. **Packet Monitoring**: Continuous monitoring of bridge contracts across chains
3. **Validation**: Address screening and packet validation
4. **Signing**: Secure signature generation via SigningService
5. **Submission**: Database submission for user collection
6. **Recovery**: Handling of missed packets and retry mechanisms
7. **Monitoring**: Continuous health checks and metrics collection

This architecture ensures **high availability**, **security**, and **reliability** for cross-chain bridge operations while maintaining operational flexibility and monitoring capabilities.