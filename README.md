# HealthChain

A decentralized framework for secure, interoperable, and patient-centric healthcare data management.

![CI Status](https://img.shields.io/github/actions/workflow/status/hegdeshashank100/healthchain/ci.yml?branch=main&style=for-the-badge)
![Discord](https://img.shields.io/discord/YOUR_DISCORD_CHANNEL_ID?style=for-the-badge&logo=discord&label=Join%20Community)

---

## 📖 Overview

HealthChain is an open-source platform designed to address the fundamental challenges of modern healthcare data management.  
It provides a robust, developer-friendly framework for building applications that leverage Distributed Ledger Technology (DLT) to create a more secure, transparent, and efficient healthcare ecosystem.

---

## ❗ The Problem

The healthcare industry operates on a complex web of fragmented and siloed data systems.  
This fragmentation leads to critical issues that impact patients, providers, and researchers alike:

- **Lack of Interoperability**: Different standards (HL7v2, CDA, FHIR) make sharing patient info costly and complex.  
- **No Patient Sovereignty**: Patients rarely control their own records.  
- **Data Insecurity & Integrity**: Centralized databases = single point of failure, PHI at risk.  
- **Inefficient Processes**: Manual, paper-based workflows slow down healthcare and add fraud risks.

---

## 🚀 Core Features

- **Decentralized Data Integrity**: Tamper-proof log of healthcare events using Hedera DLT.  
- **Patient-Centric Consent Management**: Smart contracts for granular access controls.  
- **Seamless Interoperability Engine**: Built-in adapters for FHIR, CDA, HL7v2.  
- **Secure Off-Chain Storage**: Hybrid IPFS + cloud + PostgreSQL architecture.  
- **Transparent Audit Trails**: Every action logged on the ledger for full accountability.

---

## 🏗️ System Architecture

```mermaid
graph TD
    subgraph User Layer
        A[Patients] --> C
        B[Providers] --> C
    end

    subgraph Application Layer
        C{HealthChain API Gateway}
        D[Consent Manager]
        E[Interoperability Engine]
    end

    subgraph Data & Persistence Layer
        F[PostgreSQL DB]
        G[IPFS Storage]
    end

    subgraph DLT Layer
        H{{Hedera Network}}
        I[Consensus Service]
        J[Token Service]
    end

    C --> D
    D <--> E
    D <--> F
    D <--> G
    D --> H

    H --> I
    H --> J
```

---

## ⚙️ Technology Stack

- **Backend**: Python 3.9+, FastAPI  
- **DLT**: Hedera Hashgraph (HCS, HTS, Smart Contracts)  
- **Storage**: IPFS + PostgreSQL  
- **Frontend**: React.js / React Native  
- **Deployment**: Docker, Docker Compose  

---

## 🛠️ Getting Started

### Prerequisites
- Git  
- Python 3.9+  
- Docker & Docker Compose  
- Hedera Testnet Account ([Sign up here](https://portal.hedera.com/))

### Installation
```bash
git clone https://github.com/hegdeshashank100/healthchain.git
cd healthchain

python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration
Copy `.env.example` to `.env` and fill in your credentials:
```ini
HEDERA_NETWORK=testnet
HEDERA_ACCOUNT_ID=YOUR_HEDERA_TESTNET_ACCOUNT_ID
HEDERA_PRIVATE_KEY=YOUR_HEDERA_TESTNET_PRIVATE_KEY

DATABASE_URL=postgresql://user:password@db:5432/healthchaindb
IPFS_API_ENDPOINT=http://ipfs:5001
```

### Run with Docker
```bash
docker-compose up --build
```
- API available at: `http://localhost:8000`  
- Docs: `http://localhost:8000/docs`  

---

## 📡 Usage Examples

### Python SDK
```python
from healthchain_sdk import HealthChainClient, PatientData, RecordType

client = HealthChainClient(
    account_id="YOUR_HEDERA_ACCOUNT_ID",
    private_key="YOUR_HEDERA_PRIVATE_KEY"
)

patient_data = PatientData(name="Alice Wonderland", dob="1990-01-15")
patient_id, receipt = client.patients.create(patient_data)

encrypted_file_hash = "Qm..."  # IPFS hash
client.records.add(
    patient_id=patient_id,
    record_type=RecordType.LAB_RESULT,
    ipfs_hash=encrypted_file_hash,
    description="Annual Blood Panel Results"
)
```

---

## 📚 REST API Endpoints

| Method | Endpoint                | Description |
|--------|--------------------------|-------------|
| POST   | `/api/v1/patients`      | Register new patient identity |
| GET    | `/api/v1/records/{id}`  | Fetch patient medical record metadata |
| POST   | `/api/v1/records`       | Add new encrypted medical record |
| POST   | `/api/v1/consent`       | Grant provider access |
| DELETE | `/api/v1/consent`       | Revoke provider access |

---

## 🧪 Development & Contribution

### Run Tests
```bash
pytest
```

### Contributing
1. Fork the repo  
2. Create a branch (`git checkout -b feature/AmazingFeature`)  
3. Commit (`git commit -m "Add some AmazingFeature"`)  
4. Push (`git push origin feature/AmazingFeature`)  
5. Open a Pull Request  

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## 🗺️ Roadmap

- **Near-Term (3-6 months)**: HL7v2 support, HIPAA compliance, provider portal  
- **Mid-Term (6-12 months)**: Federated learning, analytics, mobile SDKs  
- **Long-Term**: Genomics, IoT health data, decentralized ID, certifications  

---

## 📜 License

Licensed under the **Apache 2.0 License**.  
See [LICENSE](LICENSE) for details.
