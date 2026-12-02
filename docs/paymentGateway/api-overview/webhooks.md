import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Webhooks

Your account can be configured so that when certain events occur on your account, a HTTP POST request containing JSON data pertaining to that event is sent to one or more URLs of your choosing. These URLs can be configured inside your settings making a request to our team. Notifications of all events listed below are sent to all the configured URLs.
<br />

## Types of webhooks

| Type                                             | Description                                                                            |
| ------------------------------------------------ | -------------------------------------------------------------------------------------- |
| ACQUIRING_TRANSACTION_WAITING_{COUNTRY}          | Is triggered when the card transaction is waiting for processing.                      |
| ACQUIRING_TRANSACTION_WAITING_CHECKOUT_{COUNTRY} | Is triggered when the card transaction is waiting for the buyer on the payment page.   |
| ACQUIRING_TRANSACTION_AUTHORIZED_{COUNTRY}       | Is triggered when the card transaction is authorized.                                  |
| ACQUIRING_TRANSACTION_DECLINED_{COUNTRY}         | Is triggered when the card transaction is declined.                                    |
| ACQUIRING_TRANSACTION_SETTLED_{COUNTRY}          | Is triggered when the card transaction is settled.                                     |
| ACQUIRING_TRANSACTION_CANCELLED_{COUNTRY}        | Is triggered when the card transaction is cancelled.                                   |
| ACQUIRING_TRANSACTION_EXPIRED_{COUNTRY}          | Is triggered when the card transaction expires before it is completed.                 |
| ACQUIRING_TRANSACTION_FAILED_{COUNTRY}           | Is triggered when the card transaction fails.                                          |
| THREE_DS_AUTHENTICATION_ACCEPTED                 | Is triggered when the 3DS authentication is accepted.                                  |
| THREE_DS_AUTHENTICATION_REJECTED                 | Is triggered when the 3DS authentication is rejected.                                  |
| THREE_DS_AUTHENTICATION_FAILED                   | Is triggered when the 3DS authentication fails.                                        |
| BANK_TRANSFER_DEPOSIT_WAITING_{COUNTRY}          | Is triggered when a bank transfer pay-in is waiting for the payer.                     |
| BANK_TRANSFER_DEPOSIT_WAITING_CHECKOUT_{COUNTRY} | Is triggered when a bank transfer pay-in is waiting for the payer on the payment page. |
| BANK_TRANSFER_DEPOSIT_AUTHORIZED_{COUNTRY}       | Is triggered when a bank transfer pay-in is authorized.                                |
| BANK_TRANSFER_DEPOSIT_SETTLED_{COUNTRY}          | Is triggered when a bank transfer pay-in is settled.                                   |
| BANK_TRANSFER_DEPOSIT_EXPIRED_{COUNTRY}          | Is triggered when a bank transfer pay-in expires.                                      |
| BANK_TRANSFER_DEPOSIT_DENIED_{COUNTRY}           | Is triggered when a bank transfer pay-in is denied.                                    |
| BANK_TRANSFER_DEPOSIT_FAILED_{COUNTRY}           | Is triggered when a bank transfer pay-in fails.                                        |
| CASH_DEPOSIT_WAITING_{COUNTRY}                   | Is triggered when a cash pay-in is waiting for the payer.                              |
| CASH_DEPOSIT_AUTHORIZED_{COUNTRY}                | Is triggered when a cash pay-in is authorized.                                         |
| CASH_DEPOSIT_SETTLED_{COUNTRY}                   | Is triggered when a cash pay-in is settled.                                            |
| CASH_DEPOSIT_EXPIRED_{COUNTRY}                   | Is triggered when a cash pay-in expires.                                               |
| CASH_DEPOSIT_DENIED_{COUNTRY}                    | Is triggered when a cash pay-in is denied.                                             |
| CASH_DEPOSIT_FAILED_{COUNTRY}                    | Is triggered when a cash pay-in fails.                                                 |
| BANK_TRANSFER_PAYMENT_WAITING_{COUNTRY}          | Is triggered when a bank transfer payout is waiting to be processed.                   |
| BANK_TRANSFER_PAYMENT_PROCESSED_{COUNTRY}        | Is triggered when a bank transfer payout is processed.                                 |
| BANK_TRANSFER_PAYMENT_REJECTED_{COUNTRY}         | Is triggered when a bank transfer payout is rejected.                                  |
| BANK_TRANSFER_PAYMENT_REVERSED_{COUNTRY}         | Is triggered when a bank transfer payout is reversed after being processed.            |
| BANK_TRANSFER_PAYMENT_FAILED_{COUNTRY}           | Is triggered when a bank transfer payout fails.                                        |

`{COUNTRY}` is the country of the transaction: `BRA`, `ARG`, `CHL` or `PER` for card transactions, and `ARG`, `CHL` or `PER` for cash and bank transfer pay-ins and payouts. The 3DS types have no country suffix; the `country` field of the payload tells it.

<br /><br />

## Credentials (Not required)

| Type                   | Description                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| Authorization Basic    | base64<username:password>                                          |
| Authorization Bearer   | API key or token.                                                  |
| Signature Verification | Shared secret key.                                                 |
| Custom header          | Header name is not previous defined , using with api key or token. |
| mTLS                   | TLS certificate.                                                   |

<br /><br />

## Acquiring Transaction Webhooks

A field with no value is omitted or sent as `null`; treat both as absent. `third_part_amount` (the amount the buyer paid, including installment interest) and `third_part_interest_percentage` appear only for transactions paid on the hosted checkout.

### Payloads (Version 1)

<Tabs>
  <TabItem value="Authorized">

```json
{
  "id": "0197f06f-cb13-78fd-9396-6e66fa7db8ae",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": null,
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "ACQUIRING_TRANSACTION_AUTHORIZED_BRA",
  "country": "BRA",
  "status": "AUTHORIZED",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": "1234",
  "installments": 3,
  "authorized_date": "2025-07-09T14:00:00Z",
  "declined_date": null,
  "cancelled_date": null,
  "settlement_date": null,
  "scheduled_settlement_date": "2025-07-10T00:00:00Z",
  "cancelled_max_date": "2025-07-11T23:59:59Z",
  "settled_acquiring_transactions": [],
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Declined">

```json
{
  "id": "0197f06f-cb13-78fd-9396-6e66fa7db8ae",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": null,
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "ACQUIRING_TRANSACTION_DECLINED_BRA",
  "country": "BRA",
  "status": "DECLINED",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": "1234",
  "installments": 3,
  "authorized_date": null,
  "declined_date": "2025-07-09T14:00:00Z",
  "cancelled_date": null,
  "settlement_date": null,
  "scheduled_settlement_date": null,
  "cancelled_max_date": null,
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "settled_acquiring_transactions": [],
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Failed">

```json
{
  "id": "0197f06f-cb13-78fd-9396-6e66fa7db8ae",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": null,
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "ACQUIRING_TRANSACTION_FAILED_BRA",
  "country": "BRA",
  "status": "FAILED",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": "1234",
  "installments": 3,
  "authorized_date": null,
  "declined_date": null,
  "cancelled_date": null,
  "settlement_date": null,
  "scheduled_settlement_date": null,
  "cancelled_max_date": null,
  "failed_code": "ACQUIRING_TRANSACTION_NOT_FOUND",
  "failed_message": "Transação de adquirência não encontrada.",
  "settled_acquiring_transactions": [],
  "test_mode": false
}
```

  </TabItem>
</Tabs>

## Other Acquiring Transaction Statuses

Is triggered when an acquiring transaction changes to one of the statuses below. The event type is `ACQUIRING_TRANSACTION_<STATUS>_<COUNTRY>`, where `<COUNTRY>` is the country of the transaction. Notifications are sent only to the URLs configured for that exact type.

> Possible `status` values: `WAITING`, `WAITING_CHECKOUT`, `AUTHORIZED`, `DECLINED`, `SETTLED`, `CANCELLED`, `EXPIRED`, `FAILED`. The `AUTHORIZED`, `DECLINED` and `FAILED` events are described above.

A field with no value may be omitted or sent as `null`; treat both as absent. `failed_code` and `failed_message` are always present for `DECLINED`, `EXPIRED` and `FAILED`. For `CANCELLED` they appear only when the cancellation carries a reason.

### Payloads (Version 1)

<Tabs>
  <TabItem value="Waiting">

Is triggered when the transaction status changes to `WAITING`.

```json
{
  "id": "0197f1a2-3b4c-7d5e-8f60-1a2b3c4d5e6f",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "operation_id": "8c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "wallet_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "type": "ACQUIRING_TRANSACTION_WAITING_BRA",
  "country": "BRA",
  "status": "WAITING",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": null,
  "installments": 3,
  "settled_acquiring_transactions": []
}
```

  </TabItem>

  <TabItem value="WaitingCheckout">

Is triggered when the transaction status changes to `WAITING_CHECKOUT`, with the hosted checkout link and its expiration data.

```json
{
  "id": "0197f1a5-9d2e-7a3b-b4c5-6d7e8f9a0b1c",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "operation_id": "8c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "wallet_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "type": "ACQUIRING_TRANSACTION_WAITING_CHECKOUT_BRA",
  "country": "BRA",
  "status": "WAITING_CHECKOUT",
  "sales_channel": "PAYLINK",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "installments": 1,
  "payment_url": "https://checkout.example.com/pay/0197f1a5",
  "expiration_date": "2026-11-10T14:30:00Z",
  "expiration_time_minutes": 30,
  "language": "pt-BR",
  "settled_acquiring_transactions": []
}
```

  </TabItem>

  <TabItem value="Settled">

Is triggered when the transaction status changes to `SETTLED`, with the settled installments.

```json
{
  "id": "0197f06f-cb13-78fd-9396-6e66fa7db8ae",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "operation_id": "8c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "wallet_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "type": "ACQUIRING_TRANSACTION_SETTLED_BRA",
  "country": "BRA",
  "status": "SETTLED",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": "1234",
  "installments": 3,
  "authorized_date": "2026-11-09T14:00:00Z",
  "settlement_date": "2026-11-10T00:00:00Z",
  "scheduled_settlement_date": "2026-11-10T00:00:00Z",
  "cancelled_max_date": "2026-11-11T23:59:59Z",
  "settled_acquiring_transactions": [
    {
      "id": "0197f2b0-1c2d-7e3f-8a4b-5c6d7e8f9a0b",
      "installment_number": 1,
      "amount": 4330
    },
    {
      "id": "0197f2b0-2d3e-7f4a-9b5c-6d7e8f9a0b1c",
      "installment_number": 2,
      "amount": 4330
    },
    {
      "id": "0197f2b0-3e4f-7a5b-8c6d-7e8f9a0b1c2d",
      "installment_number": 3,
      "amount": 4330
    }
  ],
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Cancelled">

Is triggered when the transaction status changes to `CANCELLED`. `failed_code` and `failed_message` appear only when the cancellation carries a reason.

```json
{
  "id": "0197f3c4-4a5b-7b6c-9d7e-8f9a0b1c2d3e",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "operation_id": "8c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "wallet_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "type": "ACQUIRING_TRANSACTION_CANCELLED_BRA",
  "country": "BRA",
  "status": "CANCELLED",
  "sales_channel": "INTEGRATION",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "card_last_numbers": "1234",
  "installments": 3,
  "authorized_date": "2026-11-09T14:00:00Z",
  "cancelled_date": "2026-11-09T15:10:00Z",
  "cancelled_max_date": "2026-11-11T23:59:59Z",
  "settled_acquiring_transactions": []
}
```

  </TabItem>

  <TabItem value="Expired">

Is triggered when the transaction status changes to `EXPIRED`. `failed_code` and `failed_message` are always present; when no reason is stored, they default to `TRANSACTION_EXPIRED`.

```json
{
  "id": "0197f4d7-5b6c-7c7d-8e8f-9a0b1c2d3e4f",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "operation_id": "8c1d2e3f-4a5b-6c7d-8e9f-0a1b2c3d4e5f",
  "wallet_id": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d",
  "type": "ACQUIRING_TRANSACTION_EXPIRED_BRA",
  "country": "BRA",
  "status": "EXPIRED",
  "sales_channel": "PAYLINK",
  "payment_method": "CREDIT_CARD",
  "amount": 12990,
  "currency_tag": "BRL",
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone_number": "+5511912345678",
  "third_part_document_type": "CPF",
  "third_part_document": "12345678900",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "installments": 1,
  "payment_url": "https://checkout.example.com/pay/0197f4d7",
  "expiration_date": "2026-11-10T14:30:00Z",
  "expiration_time_minutes": 30,
  "language": "pt-BR",
  "failed_date": "2026-11-10T14:30:00Z",
  "failed_code": "TRANSACTION_EXPIRED",
  "failed_message": "The transaction expired before it was completed.",
  "settled_acquiring_transactions": []
}
```

  </TabItem>
</Tabs>

## Three DS Authentication Webhooks

Is triggered when a 3DS authentication is accepted, rejected or fails. These event types have no country suffix; the `country` field of the payload tells the country of the authentication.

> Possible `status` values: `ACCEPTED`, `REJECTED`, `FAILED`.

`merchant_url` and the optional address fields appear only when the authentication has a value. `failed_code` and `failed_message` are always present for `REJECTED` and `FAILED`.

### Payloads (Version 1)

<Tabs>
  <TabItem value="ThreeDsAccepted">

Is triggered when the 3DS authentication is accepted.

```json
{
  "id": "0197f6f2-7d8e-7e9f-8a0b-1c2d3e4f5a6b",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "type": "THREE_DS_AUTHENTICATION_ACCEPTED",
  "country": "BRA",
  "status": "ACCEPTED",
  "payment_method": "DEBIT_CARD",
  "currency_tag": "BRL",
  "amount": 14990,
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone": "+5511912345678",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "merchant_url": "https://merchant.example.com",
  "created_at": "2026-11-10T17:00:00Z",
  "updated_at": "2026-11-10T17:00:05Z"
}
```

  </TabItem>

  <TabItem value="ThreeDsRejected">

Is triggered when the 3DS authentication is rejected.

```json
{
  "id": "0197f6f8-8e9f-7f0a-9b1c-2d3e4f5a6b7c",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "type": "THREE_DS_AUTHENTICATION_REJECTED",
  "country": "BRA",
  "status": "REJECTED",
  "payment_method": "DEBIT_CARD",
  "currency_tag": "BRL",
  "amount": 14990,
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone": "+5511912345678",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "merchant_url": "https://merchant.example.com",
  "failed_code": "THREE_DS_REJECTED_BY_ISSUER",
  "failed_message": "The cardholder authentication was rejected.",
  "created_at": "2026-11-10T17:00:00Z",
  "updated_at": "2026-11-10T17:02:00Z"
}
```

  </TabItem>

  <TabItem value="ThreeDsFailed">

Is triggered when the 3DS authentication fails.

```json
{
  "id": "0197f6fb-9f0a-7a1b-8c2d-3e4f5a6b7c8d",
  "user_id": "3f9c2e1a-7b8d-4c5e-9f01-2a3b4c5d6e7f",
  "type": "THREE_DS_AUTHENTICATION_FAILED",
  "country": "BRA",
  "status": "FAILED",
  "payment_method": "DEBIT_CARD",
  "currency_tag": "BRL",
  "amount": 14990,
  "third_part_name": "João Silva",
  "third_part_email": "joao.silva@example.com",
  "third_part_phone": "+5511912345678",
  "third_part_address_street": "Rua das Flores",
  "third_part_address_number": "123",
  "third_part_address_city": "São Paulo",
  "third_part_address_federative_unit": "SP",
  "third_part_address_zip_code": "01234567",
  "third_part_address_country": "BR",
  "third_part_address_neighborhood": "Jardins",
  "third_part_address_complement": "Apto 45",
  "merchant_url": "https://merchant.example.com",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "created_at": "2026-11-10T17:00:00Z",
  "updated_at": "2026-11-10T17:02:00Z"
}
```

  </TabItem>
</Tabs>

## Bank Transfer Pay-in Webhooks

Is triggered when the status of a bank transfer deposit changes.

> Possible `status` values: `WAITING`, `WAITING_CHECKOUT`, `AUTHORIZED`, `SETTLED`, `EXPIRED`, `DENIED`, `FAILED`<br />
> Countries: ARG, CHL, PER<br />

### Payloads (Version 1)

Version 2 sends the same payload as Version 1. `cbu`, `cuit` and `bank_code` are Argentina fields and are omitted when not set. `payment_bank_url` is omitted for some deposits. `failed_code` and `failed_message` are present only for `EXPIRED`, `DENIED` and `FAILED`.

<Tabs>
  <TabItem value="Waiting">

Is triggered when a deposit is created and waits for the payer's transfer.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": "0197f0a2-7d1e-7a4b-8c2d-3e4f5a6b7c8d",
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "BANK_TRANSFER_DEPOSIT_WAITING_ARG",
  "status": "WAITING",
  "country": "ARG",
  "amount": 1500000,
  "currency_tag": "ARS",
  "payment_url": "https://pay.example.com/checkout/abc123",
  "payment_bank_url": "https://bank.example.com/transfer/abc123",
  "bank_code": "007",
  "cbu": "0000003100010000000001",
  "cuit": "20123456786",
  "expiration_time_minutes": 60,
  "language": "es",
  "third_part_name": "Juan",
  "third_part_last_name": "Perez",
  "third_part_email": "juan.perez@example.com",
  "third_part_phone": "+5491123456789",
  "third_part_document": "20123456786",
  "third_part_document_type": "CUIT",
  "third_part_address_zip_code": "C1043",
  "third_part_address_street": "Av. Corrientes",
  "third_part_address_number": "1234",
  "third_part_address_city": "Buenos Aires",
  "third_part_address_state": "CABA",
  "third_part_address_country": "AR",
  "payment_instructions": null,
  "expiration_date": "2026-12-02T15:00:00.000Z",
  "created_at": "2026-12-02T14:00:00.000Z",
  "updated_at": "2026-12-02T14:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Waiting checkout">

Is triggered when a deposit created through checkout is waiting for the payer. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_WAITING_CHECKOUT_ARG",
  "status": "WAITING_CHECKOUT",
  "country": "ARG",
  "updated_at": "2026-12-02T14:05:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Authorized">

Is triggered when the deposit is authorized. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_AUTHORIZED_ARG",
  "status": "AUTHORIZED",
  "authorized_date": "2026-12-02T14:10:00.000Z",
  "updated_at": "2026-12-02T14:10:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Settled">

Is triggered when the deposit is settled. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_SETTLED_ARG",
  "status": "SETTLED",
  "settlement_date": "2026-12-03T00:00:00.000Z",
  "updated_at": "2026-12-03T00:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Expired">

Is triggered when the deposit expires. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_EXPIRED_ARG",
  "status": "EXPIRED",
  "failed_code": "TRANSACTION_EXPIRED",
  "failed_message": "The transaction expired before it was completed.",
  "failed_date": "2026-12-02T15:00:00.000Z",
  "updated_at": "2026-12-02T15:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Denied">

Is triggered when the deposit is denied. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_DENIED_ARG",
  "status": "DENIED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T14:20:00.000Z",
  "updated_at": "2026-12-02T14:20:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Failed">

Is triggered when the deposit fails. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0a1-5b2e-7c3d-9e4f-0a1b2c3d4e5f",
  "type": "BANK_TRANSFER_DEPOSIT_FAILED_ARG",
  "status": "FAILED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T14:20:00.000Z",
  "updated_at": "2026-12-02T14:20:00.000Z",
  "test_mode": false
}
```

  </TabItem>
</Tabs>

## Cash Pay-in Webhooks

Is triggered when the status of a cash deposit changes.

> Possible `status` values: `WAITING`, `AUTHORIZED`, `SETTLED`, `EXPIRED`, `DENIED`, `FAILED`<br />
> Countries: ARG, CHL, PER<br />

### Payloads (Version 1)

`payment_instructions` is present only when the payer has payment instructions, and lists the bank options with their payment codes. `failed_code` and `failed_message` are present for `EXPIRED`, `DENIED` and `FAILED`.

<Tabs>
  <TabItem value="Waiting">

Is triggered when the cash deposit is waiting for the payer.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": "0197f0d2-4e5f-7a7b-9c8d-9e0f1a2b3c4d",
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "CASH_DEPOSIT_WAITING_PER",
  "status": "WAITING",
  "country": "PER",
  "amount": 50000,
  "currency_tag": "PEN",
  "expiration_time_minutes": 1440,
  "payment_url": "https://pay.example.com/cash/xyz789",
  "language": "es",
  "third_part_name": "Ana",
  "third_part_last_name": "Lopez",
  "third_part_email": "ana.lopez@example.com",
  "third_part_phone": "+51912345678",
  "third_part_document": "45678912",
  "third_part_document_type": "DNI",
  "deposit_description": "Order 1042",
  "third_part_address_zip_code": "15074",
  "third_part_address_street": "Av. Javier Prado Este",
  "third_part_address_number": "100",
  "third_part_address_city": "Lima",
  "third_part_address_state": "Lima",
  "third_part_address_country": "PE",
  "payment_instructions": {
    "payment_expiration_datetime_utc": "2026-12-03T14:00:00.000Z",
    "payment_instructions_by_bank": [
      {
        "bank_id": "bank-01",
        "bank_name": "Example Bank",
        "payment_code": "123456789",
        "agreement_code": "99887",
        "barcode": "00000000000000000000000000000000000000000000",
        "beneficiary": "Merchant Example",
        "instructions": [
          {
            "step_number": 1,
            "step_instruction": "Go to any branch and ask to pay a reference."
          }
        ]
      }
    ]
  },
  "expiration_date": "2026-12-03T14:00:00.000Z",
  "created_at": "2026-12-02T18:00:00.000Z",
  "updated_at": "2026-12-02T18:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Authorized">

Is triggered when the cash deposit is authorized. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "type": "CASH_DEPOSIT_AUTHORIZED_PER",
  "status": "AUTHORIZED",
  "authorized_date": "2026-12-02T18:20:00.000Z",
  "updated_at": "2026-12-02T18:20:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Settled">

Is triggered when the cash deposit is settled. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "type": "CASH_DEPOSIT_SETTLED_PER",
  "status": "SETTLED",
  "settlement_date": "2026-12-03T00:00:00.000Z",
  "updated_at": "2026-12-03T00:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Expired">

Is triggered when the cash deposit expires. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "type": "CASH_DEPOSIT_EXPIRED_PER",
  "status": "EXPIRED",
  "failed_code": "TRANSACTION_EXPIRED",
  "failed_message": "The transaction expired before it was completed.",
  "failed_date": "2026-12-03T14:00:00.000Z",
  "updated_at": "2026-12-03T14:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Denied">

Is triggered when the cash deposit is denied. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "type": "CASH_DEPOSIT_DENIED_PER",
  "status": "DENIED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T18:30:00.000Z",
  "updated_at": "2026-12-02T18:30:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Failed">

Is triggered when the cash deposit fails. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0d1-3d4e-7f6a-8b7c-8d9e0f1a2b3c",
  "type": "CASH_DEPOSIT_FAILED_PER",
  "status": "FAILED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T18:30:00.000Z",
  "updated_at": "2026-12-02T18:30:00.000Z",
  "test_mode": false
}
```

  </TabItem>
</Tabs>

## Bank Transfer Payout Webhooks

Is triggered when the status of a bank transfer payment changes.

> Possible `status` values: `WAITING`, `PROCESSED`, `REJECTED`, `REVERSED`, `FAILED`<br />
> Countries: ARG, CHL, PER<br />

### Payloads (Version 1)

`failed_code` and `failed_message` are present for `REJECTED`, `REVERSED` and `FAILED`. `authorized_date`, `succeeded_date` and `failed_date` are omitted when not set.

<Tabs>
  <TabItem value="Waiting">

Is triggered when the payment is waiting to be processed.

```json
{
  "id": "0197f0c1-2b3c-7d4e-9f5a-6b7c8d9e0f1a",
  "user_id": "df4fbd15-6c3e-4327-9bb2-1cfd7f5d6b43",
  "operation_id": "0197f0c2-3c4d-7e5f-8a6b-7c8d9e0f1a2b",
  "wallet_id": "5a78db37-95e0-48b5-b3f7-e8f4c1e3ed9f",
  "type": "BANK_TRANSFER_PAYMENT_WAITING_ARG",
  "status": "WAITING",
  "country": "ARG",
  "amount": 250000,
  "currency_tag": "ARS",
  "third_part_name": "Maria",
  "third_part_last_name": "Gomez",
  "third_part_email": "maria.gomez@example.com",
  "third_part_phone": "+5491155556666",
  "third_part_document": "27123456789",
  "third_part_document_type": "CUIT",
  "third_part_address_zip_code": "C1043",
  "third_part_address_street": "Av. Corrientes",
  "third_part_address_number": "500",
  "third_part_address_city": "Buenos Aires",
  "third_part_address_state": "CABA",
  "third_part_address_country": "AR",
  "third_part_bank_code": "007",
  "third_part_account_type": "CA",
  "third_part_account_number": "1234567890",
  "created_at": "2026-12-02T17:00:00.000Z",
  "updated_at": "2026-12-02T17:00:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Processed">

Is triggered when the payment is processed. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0c1-2b3c-7d4e-9f5a-6b7c8d9e0f1a",
  "type": "BANK_TRANSFER_PAYMENT_PROCESSED_ARG",
  "status": "PROCESSED",
  "succeeded_date": "2026-12-02T17:02:00.000Z",
  "updated_at": "2026-12-02T17:02:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Rejected">

Is triggered when the payment is rejected. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0c1-2b3c-7d4e-9f5a-6b7c8d9e0f1a",
  "type": "BANK_TRANSFER_PAYMENT_REJECTED_ARG",
  "status": "REJECTED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T17:02:00.000Z",
  "updated_at": "2026-12-02T17:02:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Reversed">

Is triggered when a processed payment is reversed. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0c1-2b3c-7d4e-9f5a-6b7c8d9e0f1a",
  "type": "BANK_TRANSFER_PAYMENT_REVERSED_ARG",
  "status": "REVERSED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "updated_at": "2026-12-02T17:30:00.000Z",
  "test_mode": false
}
```

  </TabItem>

  <TabItem value="Failed">

Is triggered when the payment fails. Other fields are the same as the Waiting payload.

```json
{
  "id": "0197f0c1-2b3c-7d4e-9f5a-6b7c8d9e0f1a",
  "type": "BANK_TRANSFER_PAYMENT_FAILED_ARG",
  "status": "FAILED",
  "failed_code": "PSP_UNKNOWN_ERROR",
  "failed_message": "An unspecified error occurred at the payment service provider.",
  "failed_date": "2026-12-02T17:02:00.000Z",
  "updated_at": "2026-12-02T17:02:00.000Z",
  "test_mode": false
}
```

  </TabItem>
</Tabs>
