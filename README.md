
# VaxiTrack - Vaccine Tracking Smart Contract

A **blockchain-based vaccine tracking system** designed for secure, transparent, and auditable management of vaccine batches, healthcare providers, and patient vaccination records.
This contract enables decentralized management of vaccine supply chains, ensuring authenticity, traceability, and accountability from production to administration.

---

## 📜 Overview

This **Clarity smart contract** implements a decentralized vaccine management and tracking system with the following core features:

* **Vaccine Batch Management** – Register, monitor, and audit vaccine batches with expiry and temperature data.
* **Storage Facility Management** – Manage facilities with defined storage capacities and temperature tracking.
* **Healthcare Provider Authorization** – Verify and authorize providers with role and credential expiration.
* **Vaccination Record Tracking** – Track each patient’s vaccination history, doses, and follow-ups.
* **Governance & Ownership Control** – Controlled by a contract owner with the ability to delegate ownership.

---

## 🧠 Key Functional Areas

### 1. Contract Ownership

* **Variable:** `vaccine-contract-owner`
* **Purpose:** Stores the principal (address) of the contract owner.
* **Functions:**

  * `transfer-contract-ownership (new-contract-owner principal)`

    * Allows the current contract owner to transfer ownership.
    * Ensures only the owner can execute ownership transfers.

---

### 2. Error Handling

Error codes are defined for precise contract feedback:

| Error Constant                        | Code   | Meaning                             |
| ------------------------------------- | ------ | ----------------------------------- |
| `ERROR-NOT-AUTHORIZED`                | `u100` | Sender not authorized               |
| `ERROR-INVALID-BATCH`                 | `u101` | Batch data invalid                  |
| `ERROR-BATCH-EXISTS`                  | `u102` | Vaccine batch already registered    |
| `ERROR-BATCH-NOT-FOUND`               | `u103` | Batch not found                     |
| `ERROR-INSUFFICIENT-VACCINE-QUANTITY` | `u104` | Not enough vaccine available        |
| `ERROR-INVALID-PATIENT-ID`            | `u105` | Patient ID invalid                  |
| `ERROR-PATIENT-ALREADY-VACCINATED`    | `u106` | Duplicate vaccination attempt       |
| `ERROR-TEMPERATURE-OUT-OF-RANGE`      | `u107` | Temperature beyond acceptable range |
| `ERROR-VACCINE-BATCH-EXPIRED`         | `u108` | Batch expired                       |
| `ERROR-INVALID-VACCINATION-LOCATION`  | `u109` | Invalid location specified          |
| `ERROR-MAXIMUM-DOSES-REACHED`         | `u110` | Patient reached dose limit          |
| `ERROR-MINIMUM-DOSE-INTERVAL-NOT-MET` | `u111` | Dose administered too early         |
| `ERROR-CONTRACT-OWNER-ONLY`           | `u112` | Restricted to contract owner        |
| `ERROR-INVALID-INPUT`                 | `u113` | Invalid string or number input      |
| `ERROR-INVALID-EXPIRY-DATE`           | `u114` | Expiry date must be in the future   |
| `ERROR-INVALID-STORAGE-CAPACITY`      | `u115` | Storage capacity must be > 0        |

---

### 3. Constants

| Constant                      | Value          | Description                               |
| ----------------------------- | -------------- | ----------------------------------------- |
| `MINIMUM-STORAGE-TEMPERATURE` | `-70`          | Minimum vaccine storage temperature (°C)  |
| `MAXIMUM_STORAGE_TEMPERATURE` | `8`            | Maximum vaccine storage temperature (°C)  |
| `MINIMUM-DAYS-BETWEEN-DOSES`  | `u21`          | Minimum interval between doses            |
| `MAXIMUM-DOSES-PER-PATIENT`   | `u4`           | Max allowable doses per patient           |
| `CURRENT_BLOCK`               | `block-height` | Current blockchain block height reference |

---

### 4. Data Maps

#### 🧪 `vaccine-batches`

Stores metadata for each vaccine batch.

| Field                      | Type                 | Description                                |
| -------------------------- | -------------------- | ------------------------------------------ |
| `vaccine-batch-id`         | `(string-ascii 32)`  | Unique batch ID                            |
| `vaccine-manufacturer`     | `(string-ascii 50)`  | Manufacturer name                          |
| `vaccine-name`             | `(string-ascii 50)`  | Vaccine type or name                       |
| `manufacturing-date`       | `uint`               | Block height or timestamp of manufacturing |
| `batch-expiry-date`        | `uint`               | Expiration block height                    |
| `available-doses`          | `uint`               | Remaining vaccine doses                    |
| `storage-temperature`      | `int`                | Current temperature of batch               |
| `batch-status`             | `(string-ascii 20)`  | e.g. “active”, “compromised”               |
| `temperature-breach-count` | `uint`               | Times batch exceeded safe temperature      |
| `storage-facility`         | `(string-ascii 100)` | Facility where stored                      |
| `additional-batch-notes`   | `(string-ascii 500)` | Optional notes or audit trail              |

---

#### 🧍‍♂️ `patient-vaccination-records`

Stores vaccination records per patient.

| Field                          | Type                            | Description                        |
| ------------------------------ | ------------------------------- | ---------------------------------- |
| `patient-identifier`           | `(string-ascii 32)`             | Unique patient ID                  |
| `vaccination-history`          | `(list 10 {...})`               | List of vaccination events         |
| `completed-doses`              | `uint`                          | Count of doses administered        |
| `reported-side-effects`        | `(list 5 (string-ascii 200))`   | Reported side effects              |
| `vaccination-exemption-reason` | `(optional (string-ascii 200))` | Reason for exemption if applicable |

---

#### 🏥 `healthcare-providers`

Tracks authorized providers.

| Field                     | Type                 | Description                 |
| ------------------------- | -------------------- | --------------------------- |
| `principal`               | `principal`          | Provider’s address          |
| `provider-role`           | `(string-ascii 20)`  | Role (doctor, nurse, admin) |
| `healthcare-facility`     | `(string-ascii 100)` | Facility where they work    |
| `credentials-expiry-date` | `uint`               | When credentials expire     |

---

#### 🏭 `vaccine-storage-facilities`

Tracks storage facility data.

| Field                          | Type                 | Description                                     |
| ------------------------------ | -------------------- | ----------------------------------------------- |
| `facility-id`                  | `(string-ascii 100)` | Unique facility ID                              |
| `facility-address`             | `(string-ascii 200)` | Physical address                                |
| `maximum-storage-capacity`     | `uint`               | Max vaccine capacity                            |
| `current-inventory`            | `uint`               | Current stock level                             |
| `facility-temperature-history` | `(list 100 {...})`   | List of temperature readings (timestamp + temp) |

---

## ⚙️ Core Functions

### 🔒 Read-Only Functions

#### `get-vaccine-contract-owner`

> Returns the current contract owner.

```clarity
(get-vaccine-contract-owner)
```

#### `is-provider-authorized (provider-address principal)`

> Verifies whether a provider is authorized and their credentials are valid.

```clarity
(is-provider-authorized 'ST1234ABCD)
```

Returns: `true` or `false`

---

### 🚀 Public Functions

#### 1. `transfer-contract-ownership (new-contract-owner principal)`

> Allows the current owner to delegate control.

```clarity
(transfer-contract-ownership 'ST5678XYZ)
```

#### 2. `register-storage-facility (facility-id facility-address maximum-storage-capacity)`

> Adds a new storage facility.

```clarity
(register-storage-facility "Facility-A" "123 Health St, City" u10000)
```

**Only the contract owner can call this.**

---

#### 3. `register-vaccine-batch (...)`

> Registers a new vaccine batch with manufacturer details, storage temperature, and expiry date.

```clarity
(register-vaccine-batch 
    "BATCH-001"
    "Pfizer Inc."
    "Comirnaty"
    u1000
    u2000
    u500
    -20
    "Facility-A"
)
```

**Validations include:**

* Authorized provider only
* Unique batch ID
* Future expiry date
* Valid temperature range
* Valid storage facility

---

#### 4. `record-temperature-breach (vaccine-batch-id breach-temperature)`

> Records a temperature breach for a vaccine batch.

```clarity
(record-temperature-breach "BATCH-001" -10)
```

If the breach count exceeds 2, the batch is marked **"compromised"**.

---

## 🧩 Internal Validation Functions

| Function                        | Purpose                                 |
| ------------------------------- | --------------------------------------- |
| `is-vaccine-contract-owner`     | Checks if `tx-sender` is contract owner |
| `validate-string-32/50/100/200` | Ensures strings are non-empty           |
| `validate-future-date`          | Ensures date > current block            |
| `validate-storage-capacity`     | Ensures capacity > 0                    |

---

## 🔐 Access Control

| Action                    | Authorized By                  |
| ------------------------- | ------------------------------ |
| Transfer ownership        | Contract Owner                 |
| Register facility         | Contract Owner                 |
| Register batch            | Authorized Healthcare Provider |
| Record temperature breach | Authorized Healthcare Provider |

---

## 🧾 Future Extensions (Suggested Enhancements)

* **Vaccination Recording Function:** Log patient vaccinations with dose tracking.
* **Side Effect Reporting:** Allow providers to append medical notes or side effects.
* **Batch Recall Mechanism:** Mark compromised batches as inactive or recalled.
* **Temperature Monitoring Integration:** On-chain IoT temperature updates.
* **Automated Notifications:** On-chain events for temperature or expiry alerts.

---

## 🧪 Testing Recommendations

Use **Clarity CLI** or **Clarinet** (Stacks test framework):

```bash
clarinet test
```

Test Scenarios:

1. Registering a new vaccine batch
2. Attempting to register a duplicate batch
3. Simulating temperature breaches
4. Verifying ownership transfer restrictions
5. Ensuring provider authorization works

---

## 🏁 Summary

This contract provides a **secure, auditable, and extendable foundation** for managing vaccines on-chain — ensuring trust, traceability, and safety across the vaccine lifecycle.

**Key Highlights:**

* Granular access control
* Immutable vaccination and storage records
* Transparent supply chain tracking
* Strong validation logic for all critical inputs

---

### 📄 License

This smart contract can be licensed under **MIT** or **Apache 2.0**, depending on your project’s open-source policy.

