# Flatex API Documentation

This documentation provides a comprehensive guide to the Flatex trading API, extracted from the flatex-order-bot repository. It is designed to help developers create API client libraries in any language (e.g., Go).

## Table of Contents

1. [Base Configuration](#base-configuration)
2. [Authentication](#authentication)
3. [API Endpoints](#api-endpoints)
4. [Request/Response Structure](#requestresponse-structure)
5. [Error Codes](#error-codes)
6. [Order Types](#order-types)
7. [Data Models](#data-models)

---

## Base Configuration

### API Base URL
```
https://flatex.guidants-trading.de/proxy
```

### HTTP Configuration
- **Method**: POST (for all endpoints)
- **Content-Type**: `application/json`
- **Timeout**: 5000ms (recommended)
- **Provider**: `flatex_at`
- **Platform**: `android`

### Required Request Headers
```http
Content-Type: application/json
```

### Standard Request Envelope
All requests follow this structure:
```json
{
  "action": "<action_name>",
  "args": {
    // Action-specific arguments
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

---

## Authentication

### 1. Initial Login (processLogon)

**Action**: `processLogon`

**Request**:
```json
{
  "action": "processLogon",
  "args": {
    "principal": "your_customer_id",
    "credential": {
      "credentialName": "PIN",
      "credential": "SHA256_HASH_OF_PASSWORD"
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Password Hashing**:
```
SHA256(password) -> lowercase hex string
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "session": {
    "sessionId": "session_id_string"
  },
  "authenticationMethodList": [
    {
      "name": "pTAN",
      // ... other methods
    }
  ]
}
```

**Important**: Save the `sessionId` for all subsequent requests.

### 2. Get Account Information (processPreparation)

**Action**: `processPreparation`

**Request**:
```json
{
  "action": "processPreparation",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "accountCashList": [
    {
      "number": "account_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    }
  ],
  "depotList": [
    {
      "number": "depot_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    }
  ]
}
```

**Important**: Save account and depot information for trading operations.

### 3. Session Keep-Alive (processPing)

**Action**: `processPing`

**Frequency**: Every 5 minutes to keep session active

**Request**:
```json
{
  "action": "processPing",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  }
}
```

### 4. Two-Factor Authentication (pTAN)

#### 4.1 Request pTAN (processSubmitCredential)

**Action**: `processSubmitCredential`

**Request**:
```json
{
  "action": "processSubmitCredential",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id",
      "authenticationMethod": "pTAN"
    },
    "sessionCredential": true
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "identificationUseCase": {
    "authUseCaseId": "auth_use_case_id"
  }
}
```

#### 4.2 Confirm pTAN (processConfirmAuthUseCase)

**Action**: `processConfirmAuthUseCase`

**Request**:
```json
{
  "action": "processConfirmAuthUseCase",
  "isPerformOrder": false,
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id",
      "authenticationMethod": "pTAN",
      "transactionPin": "SHA256_HASH_OF_TRANSACTION_PIN"
    },
    "authUseCaseId": "auth_use_case_id_from_previous_step"
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  }
}
```

---

## API Endpoints

### Account Information

#### Get Account Balance (processBalance)

**Action**: `processBalance`

**Request**:
```json
{
  "action": "processBalance",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    },
    "account": {
      "number": "account_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    },
    "synchron": true
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "balance": {
    "value": "1234.56",
    "currency": "EUR"
  },
  "maxBuyingPower": {
    "value": "5000.00",
    "currency": "EUR"
  },
  "creditLine": {
    "value": "10000.00",
    "currency": "EUR"
  }
}
```

#### Get Portfolio/Holdings (processPortfolio)

**Action**: `processPortfolio`

**Request**:
```json
{
  "action": "processPortfolio",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    },
    "depot": {
      "number": "depot_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    },
    "synchron": true
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "portfolioValue": {
    "value": "25000.00",
    "currency": "EUR"
  },
  "depotValue": {
    "value": "25000.00",
    "currency": "EUR"
  },
  "paperList": [
    {
      "paper": {
        "isin": "US0378331005",
        "name": "Apple Inc.",
        "wkn": "865985"
      },
      "quantity": {
        "value": "10"
      },
      "currentPrice": {
        "value": "150.00",
        "currency": "USD"
      },
      "marketValue": {
        "value": "1500.00",
        "currency": "EUR"
      }
    }
  ]
}
```

### Order Management

#### Get Order List (processOrderList)

**Action**: `processOrderList`

**Request**:
```json
{
  "action": "processOrderList",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    },
    "depot": {
      "number": "depot_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    },
    "archivedOrdersOnly": false,
    "openOrdersOnly": true,
    "synchron": true
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "orderList": [
    {
      "orderId": "order_id_string",
      "orderState": 1,
      "orderStateText": "entgegengenommen",
      "sell": false,
      "paper": {
        "isin": "US0378331005",
        "name": "Apple Inc."
      },
      "quantity": {
        "value": "10"
      },
      "limit": {
        "value": "145.00",
        "currency": "USD"
      },
      "validityKind": 1,
      "stockExchange": "NASDAQ"
    }
  ]
}
```

**Order States**:
- `1` - entgegengenommen (received)
- `2` - gerouted (routed)
- `4` - ausgeführt (executed)
- `5` - gestrichen (cancelled)
- `7` - abgelaufen (expired)
- `11` - abgelehnt (rejected)

**Validity Kinds**:
- `1` - Tagesgültig (valid for day)
- `2` - Gültig bis Monatsende (valid until end of month)
- `3` - Gültig bis [date] (valid until specific date)

#### Get Order Details (processGetOrder)

**Action**: `processGetOrder`

**Request**:
```json
{
  "action": "processGetOrder",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    },
    "orderId": "order_id",
    "detailLevel": 3
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

#### Place Order (processPlaceOrder)

**Action**: `processPlaceOrder`

**Request (Market Order Example)**:
```json
{
  "action": "processPlaceOrder",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id",
      "authenticationMethod": "pTAN",
      "transactionPin": "SHA256_HASH_OF_TRANSACTION_PIN",
      "sessionCredential": true
    },
    "order": {
      "sell": false,
      "paper": {
        "isin": "US0378331005"
      },
      "value": {
        "value": "10",
        "currency": "XXX"
      },
      "stockExchange": "NASDAQ",
      "validityKind": 1,
      "depot": {
        "number": "depot_number",
        "bank": {
          "bankName": "bank_name",
          "bic": "BIC_CODE",
          "blz": "BLZ_CODE",
          "countryCode": "AT"
        }
      },
      "account": {
        "number": "account_number",
        "bank": {
          "bankName": "bank_name",
          "bic": "BIC_CODE",
          "blz": "BLZ_CODE",
          "countryCode": "AT"
        }
      }
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Request (Limit Order Example)**:
```json
{
  "action": "processPlaceOrder",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id",
      "authenticationMethod": "pTAN",
      "transactionPin": "SHA256_HASH_OF_TRANSACTION_PIN",
      "sessionCredential": true
    },
    "order": {
      "sell": false,
      "paper": {
        "isin": "US0378331005"
      },
      "value": {
        "value": "10",
        "currency": "XXX"
      },
      "limit": {
        "value": "145.00",
        "currency": "USD"
      },
      "stockExchange": "NASDAQ",
      "validityKind": 1,
      "depot": { /* ... */ },
      "account": { /* ... */ }
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "orderId": "new_order_id",
  "orderState": 1,
  "orderStateText": "entgegengenommen"
}
```

#### Cancel Order (processCancelOrder)

**Action**: `processCancelOrder`

**Request**:
```json
{
  "action": "processCancelOrder",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id",
      "authenticationMethod": "pTAN",
      "transactionPin": "SHA256_HASH_OF_TRANSACTION_PIN",
      "sessionCredential": true
    },
    "depot": {
      "number": "depot_number",
      "bank": {
        "bankName": "bank_name",
        "bic": "BIC_CODE",
        "blz": "BLZ_CODE",
        "countryCode": "AT"
      }
    },
    "orderId": "order_id_to_cancel"
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  }
}
```

### Security Search

#### Search Securities (processSearchPaper)

**Action**: `processSearchPaper`

**Request**:
```json
{
  "action": "processSearchPaper",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "searchObj": {
      "searchString": "Apple",
      "searchIndicator": [0],
      "savingPlanOnly": false,
      "kindList": ["AKT", "BEZ", "ANL", "OS", "ZERT", "FOND"]
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

**Kind List (Security Types)**:
- `AKT` - Aktien (Stocks)
- `BEZ` - Bezugsrechte (Subscription Rights)
- `ANL` - Anleihen (Bonds)
- `OS` - Optionsscheine (Warrants)
- `ZERT` - Zertifikate (Certificates)
- `FOND` - Fonds (Funds)

**Response**:
```json
{
  "error": {
    "code": "0",
    "text": ""
  },
  "paperList": [
    {
      "isin": "US0378331005",
      "name": "Apple Inc.",
      "wkn": "865985",
      "kind": "AKT",
      "currency": "USD"
    }
  ]
}
```

#### Get Cost Information (processGetExAnteCostData)

**Action**: `processGetExAnteCostData`

**Purpose**: Retrieve cost disclosure (Kostenausweis) for an order

**Request**:
```json
{
  "action": "processGetExAnteCostData",
  "args": {
    "session": {
      "sessionId": "your_session_id"
    },
    "identification": {
      "customerId": "your_customer_id"
    },
    "order": {
      "sell": false,
      "paper": {
        "isin": "US0378331005"
      },
      "value": {
        "value": "10",
        "currency": "XXX"
      },
      "stockExchange": "NASDAQ"
    }
  },
  "provider": "flatex_at",
  "platform": "android"
}
```

---

## Request/Response Structure

### Standard Request Interface

```typescript
interface ProxyRequest<T> {
  action: string;
  args: T;
  provider: string;
  platform: string;
  isPerformOrder?: boolean;
}
```

### Standard Response Interface

```typescript
interface ProxyResponse {
  error: {
    code: string;
    text: string;
    errors?: Error[];
  };
  // ... action-specific fields
}
```

### Error Object

```typescript
interface Error {
  code: string;
  text: string;
  errors?: Error[];
}
```

---

## Error Codes

| Code | Constant | Description |
|------|----------|-------------|
| `0` | CODE_OK | Success - no error |
| `1` | CODE_ERROR | General error |
| `10` | CODE_SESSION_INVALID | Session expired or invalid - re-login required |
| `107` | CODE_LENGTH_INVALID | Invalid length of input data |
| `291` | CODE_IDENTIFICATION_INVALID | Invalid identification credentials |
| `304` | CODE_IDENT_REQUEST_INVALID | Invalid identification request |
| `348` | CODE_PIN_INVALID | Invalid PIN |
| `403` | CODE_CONFIRM_AUTH_USE_CASE_REQUEST_INVALID | Invalid authentication confirmation request |
| `465` | CODE_AUTH_USE_CASE_ID_INVALID | Invalid authentication use case ID |
| `PTS_100` | CODE_IDENTIFICATION_CHALLENGE_EXPIRED | Authentication challenge has expired |

### Error Handling Best Practices

1. **Session Expiration** (Code `10`): Re-authenticate using `processLogon`
2. **Authentication Errors** (Codes `291`, `304`, `348`, `403`, `465`, `PTS_100`):
   - Verify credentials
   - Request new authentication challenge
   - Check transaction PIN hash
3. **General Errors** (Code `1`): Check the `error.text` field for details

---

## Order Types

The Flatex API supports the following order types:

### 1. Market Order
- **Buy**: `sell: false`, no limit/stop fields
- **Sell**: `sell: true`, no limit/stop fields

### 2. Limit Order
- **Buy Limit**: `sell: false`, `limit: { value, currency }`
- **Sell Limit**: `sell: true`, `limit: { value, currency }`

### 3. Stop Market Order
- **Buy Stop**: `sell: false`, `stop: { value, currency }`
- **Sell Stop**: `sell: true`, `stop: { value, currency }`

### 4. Stop Limit Order
- **Buy Stop Limit**: `sell: false`, `stop: { value, currency }`, `limit: { value, currency }`
- **Sell Stop Limit**: `sell: true`, `stop: { value, currency }`, `limit: { value, currency }`

### 5. Trailing Stop Market Order
- **Buy Trailing Stop**:
  ```json
  {
    "sell": false,
    "trailingStop": {
      "value": "5.00",
      "currency": "USD"
    },
    "trailingStopPercentage": false
  }
  ```
- **Sell Trailing Stop**: Similar with `sell: true`

### 6. Trailing Stop Limit Order
- **Buy Trailing Stop Limit**:
  ```json
  {
    "sell": false,
    "trailingStop": {
      "value": "5.00",
      "currency": "USD"
    },
    "trailingStopPercentage": false,
    "limit": {
      "value": "145.00",
      "currency": "USD"
    }
  }
  ```

### 7. OCO (One-Cancels-Other) Market Order
- **Buy OCO Market**:
  ```json
  {
    "sell": false,
    "ocoStop": {
      "value": "140.00",
      "currency": "USD"
    },
    "ocoLimit": {
      "value": "160.00",
      "currency": "USD"
    }
  }
  ```

### 8. OCO Limit Order
- **Buy OCO Limit**:
  ```json
  {
    "sell": false,
    "limit": {
      "value": "145.00",
      "currency": "USD"
    },
    "ocoStop": {
      "value": "140.00",
      "currency": "USD"
    },
    "ocoLimit": {
      "value": "160.00",
      "currency": "USD"
    }
  }
  ```

---

## Data Models

### Bank Object
```typescript
interface Bank {
  bankName: string;
  bic: string;
  blz: string;
  countryCode: string;  // e.g., "AT", "DE"
}
```

### Account Object
```typescript
interface Account {
  number: string;
  bank: Bank;
}
```

### Depot Object
```typescript
interface Depot {
  number: string;
  bank: Bank;
}
```

### Paper Object
```typescript
interface Paper {
  isin: string;
  name?: string;
  wkn?: string;
  kind?: string;  // AKT, BEZ, ANL, OS, ZERT, FOND
  currency?: string;
}
```

### Value Object
```typescript
interface Value {
  value: string;  // Numeric value as string
  currency: string;  // ISO currency code or "XXX" for quantity
}
```

### Session Object
```typescript
interface Session {
  sessionId: string;
}
```

### Identification Object (Basic)
```typescript
interface Identification {
  customerId: string;
}
```

### Identification Object (With Authentication)
```typescript
interface IdentificationWithAuth {
  customerId: string;
  authenticationMethod: string;  // e.g., "pTAN"
  transactionPin: string;  // SHA256 hash
  sessionCredential: boolean;  // true for session-based auth
}
```

### Order Object (Base)
```typescript
interface OrderBase {
  sell: boolean;
  paper: Paper;
  value: Value;  // Quantity (use currency: "XXX")
  stockExchange: string;
  validityKind: number;  // 1, 2, or 3
  validityDate?: string;  // Required if validityKind = 3
  depot: Depot;
  account: Account;
}
```

### Order Object (Limit Order)
```typescript
interface LimitOrder extends OrderBase {
  limit: Value;
}
```

### Order Object (Stop Order)
```typescript
interface StopOrder extends OrderBase {
  stop: Value;
}
```

### Order Object (Stop Limit Order)
```typescript
interface StopLimitOrder extends OrderBase {
  stop: Value;
  limit: Value;
}
```

### Order Object (Trailing Stop Order)
```typescript
interface TrailingStopOrder extends OrderBase {
  trailingStop: Value;
  trailingStopPercentage: boolean;
}
```

### Order Object (OCO Order)
```typescript
interface OcoOrder extends OrderBase {
  limit?: Value;  // Optional main limit
  ocoStop: Value;
  ocoLimit: Value;
}
```

---

## Implementation Notes for Go Library

### 1. Session Management
- Store session ID persistently (file or memory)
- Implement automatic ping every 5 minutes
- Handle session expiration (error code 10) with automatic re-login
- Store transaction PIN hash for quick order execution

### 2. Authentication
- Implement SHA256 hashing for passwords and transaction PINs
- Support pTAN two-factor authentication flow
- Handle authentication challenge expiration

### 3. HTTP Client
- Set timeout to 5000ms
- Accept both 2xx and 4xx status codes (validate via response body)
- Log all requests for debugging (action names)
- Implement retry logic for network failures

### 4. Error Handling
- Parse error codes from response
- Implement specific error types for each error code
- Provide human-readable error messages
- Handle nested errors in `error.errors` array

### 5. Order Management
- Support all 8 order types
- Validate order parameters before submission
- Provide builder pattern for constructing orders
- Implement order state tracking

### 6. Type Safety
- Define strict types for all request/response structures
- Use enums for order states, validity kinds, security types
- Validate currency codes
- Validate ISIN format

### 7. Testing Considerations
- Mock HTTP responses for unit tests
- Test session expiration handling
- Test all order types
- Test error scenarios

### 8. Concurrency
- Thread-safe session management
- Support multiple concurrent API calls
- Handle rate limiting if applicable

---

## API Workflow Examples

### Complete Trading Workflow

1. **Login**:
   ```
   processLogon -> Get sessionId
   ```

2. **Get Accounts**:
   ```
   processPreparation -> Get account & depot info
   ```

3. **Start Session Keep-Alive**:
   ```
   Start background goroutine: processPing every 5 minutes
   ```

4. **View Portfolio**:
   ```
   processBalance -> Get cash balance
   processPortfolio -> Get holdings
   ```

5. **Search for Security**:
   ```
   processSearchPaper -> Get ISIN
   ```

6. **Place Order with 2FA**:
   ```
   processSubmitCredential -> Get authUseCaseId
   User enters transaction PIN
   processConfirmAuthUseCase -> Confirm 2FA
   processPlaceOrder -> Place order
   ```

7. **Monitor Orders**:
   ```
   processOrderList -> Get open orders
   processGetOrder -> Get order details
   ```

8. **Cancel Order** (if needed):
   ```
   processCancelOrder -> Cancel specific order
   ```

### Session Recovery Workflow

```
API call -> Error code 10 (session invalid)
  -> processLogon (re-login)
  -> processPreparation (re-fetch accounts)
  -> Retry original API call
```

---

## Additional Resources

### File References (from repository)
- **HTTP Examples**: `/http/flatex-proxy.http`
- **Client Implementation**: `/src/connectors/flatex-client/flatex-client.ts`
- **Request Types**: `/src/connectors/flatex-client/flatex-request.ts`
- **Response Types**: `/src/connectors/flatex-client/flatex-response.ts`
- **Service Layer**: `/src/services/flatex-service.ts`

### Environment Variables
```bash
FLATEX_BASE_URL=https://flatex.guidants-trading.de/proxy
FLATEX_PRINCIPAL=your_customer_id
FLATEX_CREDENTIAL=your_password
```

---

## Appendix: Stock Exchange Codes

Common stock exchanges supported:
- `NASDAQ` - NASDAQ
- `NYSE` - New York Stock Exchange
- `XETRA` - Deutsche Börse XETRA
- `FRA` - Frankfurt Stock Exchange
- `VIE` - Vienna Stock Exchange
- `LSE` - London Stock Exchange

_(Note: Refer to Flatex documentation for complete list)_

---

## Appendix: Currency Codes

- Use ISO 4217 currency codes: `EUR`, `USD`, `GBP`, etc.
- Use `XXX` for quantity fields (not a currency)

---

## Version History

- **v1.0** (2025-11-05): Initial documentation extracted from flatex-order-bot repository

---

## License & Disclaimer

This documentation is extracted from the flatex-order-bot repository and is provided for educational and development purposes. Always refer to official Flatex API documentation for production use. Trading involves financial risk.
