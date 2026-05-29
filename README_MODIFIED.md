# 🏥 Fabric-MedChain: Medical Supply Chain with Hyperledger Fabric

<div align="center">

**A blockchain-based Medical Supply Chain Management System built on Hyperledger Fabric**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Hyperledger Fabric](https://img.shields.io/badge/Hyperledger%20Fabric-2.x-blue)](https://hyperledger-fabric.readthedocs.io/)
[![Node.js](https://img.shields.io/badge/Node.js-14+-green)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express-4.18-blue)](https://expressjs.com/)

[Overview](#-overview) • [Architecture](#-architecture) • [Features](#-features) • [Quick Start](#-quick-start) • [API Reference](#-api-reference)

</div>

---

## 📋 Overview

**Fabric-MedChain** adalah fork termodifikasi dari [Hyperledger Fabric Samples](https://github.com/hyperledger/fabric-samples) yang didesain khusus untuk **Medical Supply Chain Management**. Project ini mendemonstrasikan integrasi lengkap antara blockchain Hyperledger Fabric dengan aplikasi web modern melalui REST API dan dashboard web.

### Tujuan Utama
- ✅ Menunjukkan implementasi Hyperledger Fabric untuk use case nyata (medical supply chain)
- ✅ Memisahkan concerns: Blockchain Network, REST API Layer, dan Frontend Application
- ✅ Menyediakan arsitektur scalable dan maintainable untuk blockchain applications
- ✅ Mendokumentasikan best practices untuk integrasi Fabric dengan web applications

### Use Case
**Medical Supply Chain Tracking** - Melacak obat-obatan dari farmasi ke rumah sakit dengan transparansi penuh, immutability, dan verifiable chain of custody.

---

## 🏗️ Architecture

### Layered Architecture

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 4: FRONTEND (Bootstrap 5 + Vanilla JavaScript)       │
│ → Web Dashboard untuk Medical Supply Chain Management      │
└─────────────────────────────────────────────────────────────┘
                         ↕ HTTP/JSON
┌─────────────────────────────────────────────────────────────┐
│ Layer 3: REST API (Express.js + Node.js)                   │
│ → Bridge antara Frontend dan Blockchain Network            │
└─────────────────────────────────────────────────────────────┘
                    ↕ Fabric SDK (gRPC/TLS)
┌─────────────────────────────────────────────────────────────┐
│ Layer 2: BLOCKCHAIN NETWORK (Hyperledger Fabric)           │
│ → Pharma & Hospital Organizations, Orderer, Channel        │
└─────────────────────────────────────────────────────────────┘
                         ↕ Docker/gRPC
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: INFRASTRUCTURE (Docker + Docker Compose)          │
│ → Container orchestration, networking, volume management   │
└─────────────────────────────────────────────────────────────┘
```

### Network Topology

```
PHARMA ORGANIZATION              HOSPITAL ORGANIZATION
┌─────────────────────┐          ┌───────────────────────┐
│ pharma.example.com  │          │ hospital.example.com  │
│                     │          │                       │
│ • peer0.pharma:7051 │◄────────►│ • peer0.hospital:9051 │
│ • peer1.pharma:8051 │          │ • peer1.hospital:10051│
│ • MSP: PharmaMSP    │          │ • MSP: HospitalMSP    │
└─────────────────────┘          └───────────────────────┘
          ▲                                   ▲
          │                                   │
          └─────────────┬─────────────────────┘
                        │
            ┌───────────────────────┐
            │ ORDERING SERVICE      │
            │ orderer.example.com   │
            │ Consensus: Raft       │
            │ Port: 7050            │
            └───────────────────────┘
                        │
            ┌───────────────────────┐
            │ CHANNEL: medchannel   │
            │ • Ledger              │
            │ • World State         │
            │ • Chaincode: medchain │
            └───────────────────────┘
```

---

## ✨ Features

### 🔗 Blockchain Features

#### Smart Contract Operations
- **CreateAsset** - Membuat asset/produk baru di ledger
- **ReadAsset** - Membaca detail asset tertentu
- **UpdateAsset** - Update properti asset
- **TransferAsset** - Transfer kepemilikan asset ke organisasi lain
- **DeleteAsset** - Menghapus asset dari ledger
- **GetAllAssets** - Mengambil semua assets yang tersedia

#### Immutability & Auditability
- ✅ Semua transaksi dicatat secara immutable di ledger
- ✅ Complete audit trail dengan timestamps
- ✅ Chain of custody yang terverifikasi
- ✅ Endorsement policies untuk multi-org approval

### 🌐 REST API Features

#### API Management
- 📊 **Rate Limiting** - Configurable requests per time window
- 📝 **Request Logging** - Comprehensive logging dengan Morgan
- 🔐 **CORS Support** - Flexible origin configuration
- 🆔 **Request Tracking** - Unique ID untuk setiap request (`X-Request-ID`)
- 💪 **Error Handling** - Centralized error handler dengan context

#### Core Endpoints
```
GET    /                           Health check & API docs
GET    /health                    System health status
POST   /api/v1/invoke             Invoke chaincode (write operations)
GET    /api/v1/query              Query chaincode (read operations)
GET    /api/v1/channel/info       Channel information & stats
GET    /api/v1/chaincodes         List available chaincodes
GET    /api/v1/peers              Get peer information
```

### 🎨 Frontend Dashboard Features

#### Display Components
- **Statistics Cards** (4)
  - Total Products
  - Active Transactions
  - Network Participants
  - System Status

- **Data Tables** (2)
  - Products Inventory Table
  - Transaction History Table

- **Quick Actions** (4 buttons)
  - Add New Product
  - Transfer Product
  - Query Product
  - Refresh Status

#### User Interactions
- ➕ **Add New Product** - Modal form untuk create asset
- 🔄 **Transfer Product** - Ubah ownership asset
- 🔍 **Query Product** - Cari detail produk spesifik
- 📊 **View History** - Lihat transaction history
- 💾 **Export Data** - Export as JSON
- ⚙️ **API Configuration** - Set host, port, connection

#### Design Features
- 📱 **Responsive Design** (Mobile, Tablet, Desktop)
- 🌙 **Dark Mode Support**
- 🎨 **Bootstrap 5.3.3** - Modern UI framework
- 🎯 **Font Awesome 6.4.0** - 50+ icons
- ✨ **Smooth Animations**
- 🚀 **Single Page Application (SPA)**

---

## 📁 Project Structure

```
fabric-medchain/
│
├── 📄 README_MODIFIED.md              ← Dokumentasi ini
├── 📄 README.md                       ← Original Fabric samples README
├── 📄 CHANGELOG.md, LICENSE, etc.
│
├── 🔗 BLOCKCHAIN NETWORK
│   ├── test-network/                  # Hyperledger Fabric test network (modified)
│   │   ├── configtx/                  # Channel configuration
│   │   ├── organizations/             # Org certificates & MSP
│   │   ├── scripts/                   # Setup scripts
│   │   ├── docker-compose-*.yaml      # Docker Compose configurations
│   │   └── ...
│   │
│   ├── asset-transfer-basic/          # Sample chaincode (foundation)
│   │   ├── chaincode-go/              # Go implementation
│   │   ├── chaincode-javascript/      # JavaScript implementation
│   │   ├── chaincode-typescript/      # TypeScript implementation
│   │   ├── chaincode-java/            # Java implementation
│   │   └── chaincode-external/        # External service pattern
│   │
│   ├── asset-transfer-*/              # Other Fabric samples (reference)
│   │   ├── asset-transfer-events/
│   │   ├── asset-transfer-private-data/
│   │   ├── asset-transfer-ledger-queries/
│   │   └── ...
│   │
│   └── fabric/                        # Fabric binaries reference
│
├── 🔌 REST API LAYER (CUSTOM)
│   └── medchain-api/                  # Node.js + Express REST API
│       ├── app.js                     # Express server entry point
│       ├── package.json               # Dependencies
│       ├── .env                       # Environment variables
│       │
│       ├── config/
│       │   └── config.js              # Fabric network configuration
│       │
│       ├── controllers/
│       │   └── chaincodeController.js # Business logic
│       │       ├── invokeChaincode()   # Invoke (write)
│       │       ├── queryChaincode()    # Query (read)
│       │       └── getChannelInfo()    # Metadata
│       │
│       ├── routes/
│       │   └── chaincodeRoutes.js     # API endpoints
│       │       ├── POST /api/v1/invoke
│       │       ├── GET  /api/v1/query
│       │       ├── GET  /api/v1/channel/info
│       │       └── GET  /api/v1/chaincodes
│       │
│       ├── wallet/                    # Identity management
│       │   ├── pharma/                # Pharma org identities
│       │   │   └── admin.id
│       │   └── hospital/              # Hospital org identities
│       │       └── admin.id
│       │
│       └── middleware/
│           ├── rateLimiter.js         # Rate limiting
│           ├── errorHandler.js        # Error handling
│           └── logger.js              # Logging middleware
│
├── 🎨 FRONTEND DASHBOARD (CUSTOM)
│   └── medchain-frontend/             # Bootstrap 5 Web Dashboard
│       ├── index.html                 # Main dashboard page
│       ├── css/
│       │   ├── style.css              # Custom styles
│       │   └── bootstrap.min.css      # Bootstrap framework
│       ├── js/
│       │   ├── app.js                 # Main application logic
│       │   ├── api.js                 # API client helper
│       │   └── components.js          # UI component logic
│       └── assets/
│           └── images/
│
├── 🧪 TEST & UTILITIES
│   ├── test-application/              # Test app for network validation
│   ├── test-network-k8s/              # Kubernetes deployment (optional)
│   ├── test-network-nano-bash/        # Minimal bash version
│   ├── ci/                            # CI/CD scripts
│   │   └── scripts/                   # Automation scripts
│   └── off_chain_data/                # Off-chain data storage
│
└── 💰 TOKEN EXAMPLES (Reference)
    ├── token-erc-20/                  # ERC-20 token implementation
    ├── token-erc-721/                 # NFT implementation
    ├── token-erc-1155/                # Multi-token standard
    ├── token-sdk/                     # Token SDK
    ├── token-utxo/                    # UTXO model
    ├── auction-simple/                # Simple auction
    └── auction-dutch/                 # Dutch auction
```

---

## 🚀 Quick Start

### Prerequisites

```bash
# Required
- Docker & Docker Compose (v3.8+)
- Node.js (14.x atau lebih tinggi)
- npm (6.x atau lebih tinggi)
- Git

# Optional
- Hyperledger Fabric binaries (diunduh otomatis)
- CouchDB (untuk advanced state queries)
```

### Installation Steps

#### 1️⃣ Clone Repository
```bash
cd "c:\CUMA GILANG YANG PUNYA\hyperleedger fabric"
git clone <repository-url>
cd fabric-medchain
```

#### 2️⃣ Setup Blockchain Network
```bash
cd test-network

# Start the network (akan setup Pharma, Hospital, Orderer)
./network.sh up createChannel -ca -s couchdb

# Verify network is running
docker ps

# Expected containers:
# - peer0.pharma.example.com
# - peer1.pharma.example.com
# - peer0.hospital.example.com
# - peer1.hospital.example.com
# - orderer.example.com
# - ca_pharma, ca_hospital
# - couchdb0, couchdb1, etc.
```

#### 3️⃣ Deploy Chaincode
```bash
# Deploy medchain chaincode
./network.sh deployCC -ccn medchain -ccv 1.0 -ccl go

# Verify chaincode is installed
docker exec peer0.pharma.example.com peer chaincode list --installed

# Expected output: medchain_1.0 installed successfully
```

#### 4️⃣ Setup REST API
```bash
cd ../medchain-api

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env untuk set:
# - FABRIC_NETWORK_PATH
# - CONNECTION_PROFILE_PATH
# - WALLET_PATH
# - CHANNEL_NAME=medchannel
# - CHAINCODE_NAME=medchain

# Start API server
npm start

# Expected output:
# Server running on http://localhost:3000
# Health check: curl http://localhost:3000/health
```

#### 5️⃣ Setup Frontend Dashboard
```bash
cd ../medchain-frontend

# Option A: Simple HTTP Server
python -m http.server 8000
# Access: http://localhost:8000

# Option B: Using Node.js http-server
npm install -g http-server
http-server

# Option C: VS Code Live Server extension
# Right-click index.html → "Open with Live Server"
```

#### 6️⃣ Verify Complete Setup
```bash
# Terminal 1: Check network status
docker ps

# Terminal 2: Check API is running
curl http://localhost:3000/health
# Expected: {"status":"healthy","timestamp":"..."}

# Terminal 3: Open browser
http://localhost:8000  # Frontend
http://localhost:3000  # API docs
```

### Shutdown

```bash
# Stop network
cd test-network
./network.sh down

# Stop API (if running via npm)
# Press Ctrl+C in API terminal

# Stop frontend server
# Press Ctrl+C in frontend terminal
```

---

## 🔌 REST API Reference

### Base URL
```
http://localhost:3000
```

### Common Headers
```
Content-Type: application/json
X-Request-ID: auto-generated (optional to set)
```

### Authentication (Future Implementation)
```
Authorization: Bearer <token>  (currently optional)
```

---

### 📡 API Endpoints

#### 1. Health Check & Documentation
```http
GET /health
```

**Response (200):**
```json
{
  "status": "healthy",
  "timestamp": "2024-05-29T10:30:00Z",
  "version": "1.0.0",
  "network": "medchannel"
}
```

---

#### 2. Invoke Chaincode (Write Operations)
```http
POST /api/v1/invoke
Content-Type: application/json
```

**Request Body:**
```json
{
  "functionName": "CreateAsset",
  "args": [
    "ASPIRIN001",
    "Aspirin 500mg",
    "1000",
    "Pharma-Warehouse-01"
  ],
  "organization": "pharma"
}
```

**Response (200):**
```json
{
  "success": true,
  "transactionId": "tx_1234567890",
  "result": "Asset created successfully",
  "timestamp": "2024-05-29T10:30:00Z",
  "functionName": "CreateAsset"
}
```

**Example: TransferAsset**
```json
{
  "functionName": "TransferAsset",
  "args": ["ASPIRIN001", "Hospital-Storage-02"],
  "organization": "hospital"
}
```

---

#### 3. Query Chaincode (Read Operations)
```http
GET /api/v1/query
  ?functionName=ReadAsset
  &args=ASPIRIN001
  &organization=pharma
```

**Response (200):**
```json
{
  "success": true,
  "result": {
    "ID": "ASPIRIN001",
    "color": "Aspirin 500mg",
    "size": "1000",
    "owner": "Pharma-Warehouse-01",
    "appraisedValue": "50000"
  },
  "timestamp": "2024-05-29T10:30:00Z"
}
```

**Get All Assets:**
```http
GET /api/v1/query
  ?functionName=GetAllAssets
  &organization=pharma
```

**Response (200):**
```json
{
  "success": true,
  "result": [
    {
      "ID": "ASPIRIN001",
      "color": "Aspirin 500mg",
      "owner": "Pharma-Warehouse-01"
    },
    {
      "ID": "PARACETAMOL001",
      "color": "Paracetamol 500mg",
      "owner": "Hospital-Storage-01"
    }
  ],
  "totalCount": 2,
  "timestamp": "2024-05-29T10:30:00Z"
}
```

---

#### 4. Channel Information
```http
GET /api/v1/channel/info
  ?organization=pharma
```

**Response (200):**
```json
{
  "success": true,
  "channelName": "medchannel",
  "chaincodeName": "medchain",
  "peers": [
    {
      "name": "peer0.pharma.example.com",
      "port": 7051,
      "mspId": "PharmaMSP"
    },
    {
      "name": "peer1.pharma.example.com",
      "port": 8051,
      "mspId": "PharmaMSP"
    }
  ],
  "orderer": {
    "name": "orderer.example.com",
    "port": 7050
  },
  "timestamp": "2024-05-29T10:30:00Z"
}
```

---

#### 5. List Chaincodes
```http
GET /api/v1/chaincodes
  ?organization=pharma
```

**Response (200):**
```json
{
  "success": true,
  "chaincodes": [
    {
      "name": "medchain",
      "version": "1.0",
      "path": "asset-transfer-basic"
    }
  ],
  "timestamp": "2024-05-29T10:30:00Z"
}
```

---

### ❌ Error Responses

#### 400 - Bad Request
```json
{
  "success": false,
  "error": "Missing required parameter: functionName",
  "requestId": "req_abc123",
  "timestamp": "2024-05-29T10:30:00Z"
}
```

#### 429 - Rate Limited
```json
{
  "success": false,
  "error": "Too many requests. Please try again later.",
  "retryAfter": 60,
  "timestamp": "2024-05-29T10:30:00Z"
}
```

#### 500 - Internal Server Error
```json
{
  "success": false,
  "error": "Internal server error",
  "details": "Connection to blockchain network failed",
  "requestId": "req_xyz789",
  "timestamp": "2024-05-29T10:30:00Z"
}
```

---

## 📊 Data Flow & Workflow

### Complete Workflow: Product Transfer

```
┌─────────────────────────────────────────────────────────────┐
│ STEP 1: Pharmacy Creates New Medication Batch              │
└─────────────────────────────────────────────────────────────┘

User Action:
1. User membuka dashboard → http://localhost:8000
2. Klik "Add New Product"
3. Isi form: ID=ASPIRIN001, Name=Aspirin 500mg, Qty=1000
4. Submit form

Frontend (index.html):
5. Capture form data
6. Call api.invokeChaincode({functionName: "CreateAsset", ...})

REST API (app.js → routes → controller):
7. POST /api/v1/invoke
8. Validate parameters
9. Call chaincodeController.invokeChaincode()
10. Generate transaction ID
11. Return success response

                           ↓

┌─────────────────────────────────────────────────────────────┐
│ STEP 2: Blockchain Records Transaction                     │
└─────────────────────────────────────────────────────────────┘

Hyperledger Fabric Network:
12. API connect to peer0.pharma via Fabric SDK
13. SDK prepare chaincode invoke transaction
14. Send to peer for endorsement
15. Peer simulates transaction + signs
16. Return endorsed proposal to SDK
17. SDK collect endorsements from required peers
18. SDK send to orderer for ordering
19. Orderer include in block
20. Broadcast block to all peers
21. Peers validate + commit to ledger
22. Ledger state updated:
    {
      "ASPIRIN001": {
        "docType": "asset",
        "ID": "ASPIRIN001",
        "color": "Aspirin 500mg",
        "size": "1000",
        "owner": "PharmaMSP",
        "appraisedValue": "50000"
      }
    }

                           ↓

┌─────────────────────────────────────────────────────────────┐
│ STEP 3: Frontend Receives Confirmation                     │
└─────────────────────────────────────────────────────────────┘

Response dari API:
{
  "success": true,
  "transactionId": "tx_abc123",
  "result": "Asset created successfully",
  "timestamp": "2024-05-29T10:30:00Z"
}

Frontend Update:
23. Show success notification
24. Add row to Products Table
25. Update statistics ("Total Products: 1")
26. Store in LocalStorage untuk offline access

                           ↓

┌─────────────────────────────────────────────────────────────┐
│ STEP 4: Hospital Queries Available Products                │
└─────────────────────────────────────────────────────────────┘

User Action (Hospital):
27. Hospital user login sebagai "hospital" org
28. Lihat Products Table
29. Query: GET /api/v1/query?functionName=GetAllAssets

Blockchain Query:
30. Query tidak mengubah state (read-only)
31. Tanya ke ledger: "Siapa saja yang punya assets?"
32. Return semua assets dengan owner = any org
33. Frontend show: "1000 units Aspirin available from Pharma"

                           ↓

┌─────────────────────────────────────────────────────────────┐
│ STEP 5: Hospital Requests Transfer                         │
└─────────────────────────────────────────────────────────────┘

User Action:
34. Hospital klik product → "Transfer Product"
35. Input: newOwner = "Hospital-Storage-02"
36. Submit

API:
37. POST /api/v1/invoke
    {
      "functionName": "TransferAsset",
      "args": ["ASPIRIN001", "Hospital-Storage-02"],
      "organization": "hospital"
    }

Blockchain:
38. Hospital peer validate ownership
39. Execute TransferAsset chaincode
40. Update ledger: owner = HospitalMSP
41. Create new transaction record
42. Ledger state:
    {
      "ASPIRIN001": {
        "owner": "HospitalMSP",
        "location": "Hospital-Storage-02"
      }
    }

                           ↓

┌─────────────────────────────────────────────────────────────┐
│ STEP 6: Verification & Audit Trail                         │
└─────────────────────────────────────────────────────────────┘

Query:
43. GET /api/v1/query?functionName=ReadAsset&args=ASPIRIN001
44. Return current state + historical transactions
45. Complete chain of custody visible:
    - Created by: Pharma at 10:30
    - Transferred to: Hospital at 10:45
    - Location: Hospital-Storage-02
    - Immutable timestamp
    - Digital signatures dari both orgs
```

---

## 🔐 Security Features

### Network Security
- ✅ **TLS Communication** - All network traffic encrypted
- ✅ **MSP-based Authorization** - Organization-based access control
- ✅ **Endorsement Policies** - Multi-sig approval requirement
- ✅ **Channel Isolation** - Separate ledgers per channel

### API Security
- ✅ **Rate Limiting** - Prevent DDoS attacks
- ✅ **CORS** - Control cross-origin requests
- ✅ **Input Validation** - Sanitize all inputs
- ✅ **Error Handling** - Don't expose sensitive info
- ✅ **Request Logging** - Audit trail untuk setiap API call

### Data Integrity
- ✅ **Blockchain Immutability** - No data can be altered retroactively
- ✅ **Digital Signatures** - Cryptographic proof of authenticity
- ✅ **Merkle Tree** - Transaction integrity verification
- ✅ **Consensus** - Multi-org agreement required

---

## 🛠️ Technology Stack

### Blockchain Layer
| Component | Technology | Version |
|-----------|-----------|---------|
| Platform | Hyperledger Fabric | 2.x |
| Consensus | Raft / BFT | - |
| State DB | LevelDB / CouchDB | - |
| Chaincode | Go, JavaScript, TypeScript, Java | - |

### Backend Layer
| Component | Technology | Version |
|-----------|-----------|---------|
| Runtime | Node.js | 14+ |
| Framework | Express.js | 4.18+ |
| SDK | fabric-network | 2.2.20 |
| HTTP Client | axios | 1.3+ |
| Logging | morgan | 1.10+ |
| Rate Limiting | express-rate-limit | 6.7+ |
| Config | dotenv | 16.0+ |
| Testing | Jest | 29.5+ |

### Frontend Layer
| Component | Technology | Version |
|-----------|-----------|---------|
| Framework | Bootstrap | 5.3.3 |
| Icons | Font Awesome | 6.4.0 |
| Scripting | JavaScript (ES6+) | - |
| HTTP Client | Fetch API / axios | - |
| Storage | LocalStorage | - |
| Build | Static (no build step) | - |

### Infrastructure
| Component | Technology |
|-----------|-----------|
| Containerization | Docker |
| Orchestration | Docker Compose |
| Process Manager | PM2 / systemd |
| CI/CD | GitHub Actions (optional) |

---

## 📚 Chaincode API

### CreateAsset
```javascript
// Membuat asset baru di ledger
CreateAsset(id, color, size, owner, appraisedValue)

// Example:
invoke {
  "functionName": "CreateAsset",
  "args": [
    "ASPIRIN001",      // id
    "Aspirin 500mg",   // color (drug name)
    "1000",            // size (quantity)
    "Pharma-Warehouse",// owner
    "50000"            // appraisedValue
  ]
}

// Result: Asset created with immutable timestamp
```

### ReadAsset
```javascript
// Membaca asset dari ledger
ReadAsset(id)

// Example:
query {
  "functionName": "ReadAsset",
  "args": ["ASPIRIN001"]
}

// Result:
{
  "ID": "ASPIRIN001",
  "color": "Aspirin 500mg",
  "size": "1000",
  "owner": "Pharma-Warehouse-01",
  "appraisedValue": "50000"
}
```

### UpdateAsset
```javascript
// Update properti asset
UpdateAsset(id, color, size, owner, appraisedValue)

// Hanya owner dapat update
```

### TransferAsset
```javascript
// Transfer kepemilikan asset ke owner baru
TransferAsset(id, newOwner)

// Multi-org endorsement required
// Creates transaction record di ledger
```

### GetAllAssets
```javascript
// Retrieve semua assets
GetAllAssets()

// Result: Array semua assets dengan state terkini
```

### GetAssetHistory
```javascript
// Retrieve transaction history untuk asset tertentu
GetAssetHistory(id)

// Result: Complete audit trail
```

---

## 🔧 Configuration

### Environment Variables (.env)

```env
# Network Configuration
FABRIC_NETWORK_PATH=../test-network
CONNECTION_PROFILE_PATH=../test-network/organizations/peerOrganizations/pharma.example.com/connection-pharma.json
WALLET_PATH=./wallet

# Blockchain Configuration
CHANNEL_NAME=medchannel
CHAINCODE_NAME=medchain
CHAINCODE_VERSION=1.0

# TLS Configuration
TLS_ENABLED=true
MUTUAL_TLS_ENABLED=true
CA_CERT_PATH=../test-network/organizations/peerOrganizations/pharma.example.com/peers/peer0.pharma.example.com/tls/ca.crt

# Organization Configuration
PHARMA_MSP_ID=PharmaMSP
HOSPITAL_MSP_ID=HospitalMSP

# API Configuration
PORT=3000
HOST=localhost
NODE_ENV=development

# Rate Limiting
RATE_LIMIT_ENABLED=true
RATE_LIMIT_WINDOW=15        # minutes
RATE_LIMIT_MAX_REQUESTS=100

# CORS Configuration
CORS_ORIGIN=http://localhost:8000,http://localhost:3000

# Logging
LOG_LEVEL=info
REQUEST_LOGGING=true

# Database (untuk future use)
DB_TYPE=couchdb
DB_HOST=localhost
DB_PORT=5984
```

### Docker Compose Configuration

```yaml
# test-network/docker-compose-ca.yaml
# test-network/docker-compose-couch.yaml
# test-network/docker-compose-net.yaml

Services:
- peer0.pharma.example.com (Port 7051)
- peer1.pharma.example.com (Port 8051)
- peer0.hospital.example.com (Port 9051)
- peer1.hospital.example.com (Port 10051)
- orderer.example.com (Port 7050)
- ca_pharma (Port 7054)
- ca_hospital (Port 8054)
- couchdb0-3 (Port 5984 range)
```

---

## 📖 Usage Examples

### Example 1: Create and Transfer Product

```bash
# Terminal 1: Start frontend
cd medchain-frontend
python -m http.server 8000
# Open: http://localhost:8000

# Terminal 2: Start API
cd medchain-api
npm start
# API ready at: http://localhost:3000

# Terminal 3: Use cURL untuk interact dengan API
# Create asset
curl -X POST http://localhost:3000/api/v1/invoke \
  -H "Content-Type: application/json" \
  -d '{
    "functionName": "CreateAsset",
    "args": ["MED001", "Paracetamol 500mg", "500", "Pharma-WH1", "25000"],
    "organization": "pharma"
  }'

# Query asset
curl "http://localhost:3000/api/v1/query?functionName=ReadAsset&args=MED001&organization=pharma"

# Transfer asset
curl -X POST http://localhost:3000/api/v1/invoke \
  -H "Content-Type: application/json" \
  -d '{
    "functionName": "TransferAsset",
    "args": ["MED001", "Hospital-Storage1"],
    "organization": "hospital"
  }'

# Get all assets
curl "http://localhost:3000/api/v1/query?functionName=GetAllAssets&organization=pharma"
```

### Example 2: Query History

```bash
# Get complete transaction history untuk asset
curl "http://localhost:3000/api/v1/query?functionName=GetAssetHistory&args=MED001&organization=pharma"

# Response:
# [
#   {"TxId": "tx1", "Timestamp": "2024-05-29T10:00", "IsDelete": false, "Value": {...}},
#   {"TxId": "tx2", "Timestamp": "2024-05-29T10:15", "IsDelete": false, "Value": {...}},
# ]
```

### Example 3: Dashboard Integration

```javascript
// medchain-frontend/js/app.js
async function loadAllProducts() {
  try {
    const response = await fetch('http://localhost:3000/api/v1/query?functionName=GetAllAssets&organization=pharma');
    const data = await response.json();
    
    if (data.success) {
      renderProductTable(data.result);
      updateStatistics({totalProducts: data.result.length});
    }
  } catch (error) {
    showErrorNotification('Failed to load products: ' + error.message);
  }
}

async function transferProduct(assetId, newOwner) {
  try {
    const response = await fetch('http://localhost:3000/api/v1/invoke', {
      method: 'POST',
      headers: {'Content-Type': 'application/json'},
      body: JSON.stringify({
        functionName: 'TransferAsset',
        args: [assetId, newOwner],
        organization: 'hospital'
      })
    });
    
    const data = await response.json();
    if (data.success) {
      showSuccessNotification(`Product transferred successfully (TxID: ${data.transactionId})`);
      loadAllProducts(); // Refresh table
    }
  } catch (error) {
    showErrorNotification('Transfer failed: ' + error.message);
  }
}
```

---

## 🐛 Troubleshooting

### Network Issues

**Problem: Docker containers tidak start**
```bash
# Solution:
docker system prune -a
docker-compose down -v
./network.sh up createChannel -ca -s couchdb
```

**Problem: Port already in use**
```bash
# Find process using port 3000
lsof -i :3000
kill -9 <PID>

# Or change API port in .env
PORT=3001
```

### Chaincode Issues

**Problem: Chaincode invoke fails**
```bash
# Check peer logs
docker logs peer0.pharma.example.com

# Reinstall chaincode
./network.sh deployCC -ccn medchain -ccv 1.0 -ccl go

# Verify installation
peer lifecycle chaincode installed
```

### API Issues

**Problem: Cannot connect to blockchain**
```bash
# Check connection profile path
cat /path/to/connection-pharma.json

# Verify wallet exists
ls medchain-api/wallet/pharma/

# Check logs
npm start   # Look at console output
```

**Problem: Rate limiting too strict**
```bash
# Adjust in .env
RATE_LIMIT_WINDOW=60           # Increase window
RATE_LIMIT_MAX_REQUESTS=1000   # Increase limit
```

### Frontend Issues

**Problem: API calls return CORS error**
```bash
# Check CORS configuration in medchain-api/.env
CORS_ORIGIN=http://localhost:8000

# Check API server is running
curl http://localhost:3000/health
```

**Problem: Dashboard not loading**
```bash
# Clear browser cache
# Hard refresh: Ctrl+Shift+R

# Check frontend server is running
# Check browser console for errors (F12)
```

---

## 📝 Common Tasks

### Add New Chaincode Function

1. **Edit chaincode** (e.g., `asset-transfer-basic/chaincode-go/`)
```go
func (s *SmartContract) MyNewFunction(ctx contractapi.TransactionContextInterface, param1 string) error {
    // Implementation
    return nil
}
```

2. **Update chaincodeController.js** untuk route ke function baru
```javascript
case "MyNewFunction":
  result = await invokeChaincode(ctx, "MyNewFunction", [param1]);
  break;
```

3. **Upgrade chaincode version**
```bash
./network.sh deployCC -ccn medchain -ccv 1.1 -ccl go
```

### Add New API Endpoint

1. **Edit routes/chaincodeRoutes.js**
```javascript
router.post('/api/v1/myendpoint', async (req, res) => {
  // Implementation
  res.json({success: true, result: data});
});
```

2. **Test endpoint**
```bash
curl -X POST http://localhost:3000/api/v1/myendpoint
```

### Add New Dashboard Component

1. **Edit medchain-frontend/index.html** - tambah HTML
2. **Edit medchain-frontend/js/app.js** - tambah JavaScript logic
3. **Edit medchain-frontend/css/style.css** - tambah styling
4. **Refresh browser**

---

## 🚀 Deployment Guide

### Production Deployment

#### Backend API (using PM2)
```bash
# Install PM2 globally
npm install -g pm2

# Start with PM2
pm2 start medchain-api/app.js --name "medchain-api"
pm2 startup
pm2 save

# Monitor
pm2 monit
pm2 logs medchain-api
```

#### Frontend (using Nginx)
```bash
# Copy frontend files to Nginx root
sudo cp -r medchain-frontend/* /var/www/html/

# Configure Nginx
sudo nano /etc/nginx/sites-available/default
# Add location block untuk reverse proxy to API
location /api {
    proxy_pass http://localhost:3000;
}

# Restart Nginx
sudo systemctl restart nginx
```

#### Docker Deployment
```bash
# Build API image
cd medchain-api
docker build -t medchain-api:1.0 .

# Build Frontend image  
cd medchain-frontend
docker build -t medchain-frontend:1.0 .

# Run with docker-compose
docker-compose -f docker-compose.prod.yml up -d
```

---

## 📊 Performance Monitoring

### API Metrics
```javascript
// Monitor di medchain-api/app.js
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {
    const duration = Date.now() - start;
    console.log(`${req.method} ${req.path} - ${res.statusCode} - ${duration}ms`);
  });
  next();
});
```

### Blockchain Metrics
- TPS (Transactions Per Second)
- Block time
- Network latency
- Peer synchronization status

```bash
# Monitor Fabric network
docker stats peer0.pharma.example.com peer0.hospital.example.com orderer.example.com
```

---

## 🤝 Contributing

### How to Contribute

1. **Fork repository**
```bash
git clone <repository-url>
cd fabric-medchain
```

2. **Create feature branch**
```bash
git checkout -b feature/your-feature-name
```

3. **Make changes** dengan clean code:
- Follow ESLint rules
- Add comments untuk complex logic
- Write tests untuk new features

4. **Commit dengan message yang descriptive**
```bash
git commit -m "feat: Add new feature description"
git push origin feature/your-feature-name
```

5. **Create Pull Request** dengan:
- Clear description
- Screenshots (untuk UI changes)
- Test results
- Documentation updates

### Development Setup
```bash
# Install dev dependencies
npm install --save-dev eslint jest nodemon

# Run linter
npm run lint

# Run tests
npm test

# Start with watch mode
npm run dev
```

---

## 📄 License

Project ini menggunakan **Apache License 2.0** (sama dengan Hyperledger Fabric).

Lihat [LICENSE](./LICENSE) untuk details lengkap.

---

## 📞 Support & Resources

### Official Resources
- **Hyperledger Fabric Docs**: https://hyperledger-fabric.readthedocs.io/
- **Fabric Samples**: https://github.com/hyperledger/fabric-samples
- **Fabric SDK Node.js**: https://hyperledger.github.io/fabric-sdk-node/

### Community
- **Hyperledger Discord**: https://discord.gg/hyperledger
- **Stack Exchange**: https://ethereum.stackexchange.com/ (also covers Fabric)
- **GitHub Issues**: Create issue di repository ini

### Getting Help
1. Check the [Troubleshooting](#-troubleshooting) section
2. Search existing GitHub issues
3. Review logs: `docker logs <container-name>`
4. Ask on Hyperledger Discord community

---

## 🎯 Roadmap

### Phase 1: Current (✅ Complete)
- ✅ Blockchain network setup (Pharma + Hospital)
- ✅ REST API layer
- ✅ Frontend dashboard skeleton
- ✅ Basic chaincode operations

### Phase 2: In Progress
- 🔄 Complete frontend dashboard implementation
- 🔄 Advanced query capabilities
- 🔄 Real-time notifications
- 🔄 User authentication

### Phase 3: Planned
- ⏳ CouchDB advanced indexing
- ⏳ Multi-channel support
- ⏳ Integration dengan Hospital Management System
- ⏳ Mobile app (React Native)
- ⏳ Analytics dashboard
- ⏳ Export & Reporting
- ⏳ Kubernetes deployment guide

### Phase 4: Future Vision
- 🎯 IoT sensor integration (temperature tracking)
- 🎯 Automatic compliance checking
- 🎯 Predictive analytics
- 🎯 Smart contracts untuk automated workflows

---

## 📜 Changelog

### v1.0.0 (2024-05-29)
- Initial release
- Blockchain network dengan 2 org (Pharma + Hospital)
- REST API dengan basic endpoints
- Frontend dashboard dengan Bootstrap 5
- Documentation lengkap

Lihat [CHANGELOG.md](./CHANGELOG.md) untuk history lengkap.

---

## 📧 Contact & Attribution

**Project Maintainer**: [Your Name/Organization]
**Email**: [contact@example.com]
**Repository**: [GitHub Link]

### Credits
- Hyperledger Fabric team untuk blockchain platform
- Bootstrap team untuk CSS framework
- Font Awesome untuk icons
- Semua contributors yang membantu project ini

---

<div align="center">

### ⭐ Jika project ini membantu, silakan berikan bintang! ⭐

**Made with ❤️ for Medical Supply Chain Innovation**

[Back to Top](#-fabric-medchain-medical-supply-chain-with-hyperledger-fabric)

</div>
