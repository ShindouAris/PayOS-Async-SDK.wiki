# FastAPI Integration Guide

This guide demonstrates how to integrate the PayOS-Async-SDK with FastAPI to create a payment processing system.

## Prerequisites

- Python 3.7+
- FastAPI
- PayOS-Async-SDK
- Uvicorn (ASGI server)

## Installation

```bash
pip install fastapi uvicorn payos-async
```

## Basic Setup

Here's a complete example of how to integrate PayOS with FastAPI:

```python
from fastapi import FastAPI, HTTPException, Request
from payos import PayOS, PaymentData, ItemData
from typing import List, Optional
from pydantic import BaseModel

app = FastAPI()

# Initialize PayOS client
payos_client = PayOS(
    client_id="your_client_id",
    api_key="your_api_key",
    checksum_key="your_checksum_key"
)

# Pydantic models for request validation
class Item(BaseModel):
    name: str
    quantity: int
    price: int

class CreatePaymentRequest(BaseModel):
    order_code: int
    amount: int
    description: str
    items: Optional[List[Item]] = None
    buyer_name: Optional[str] = None
    buyer_email: Optional[str] = None
    buyer_phone: Optional[str] = None
    buyer_address: Optional[str] = None
    expired_at: Optional[int] = None

@app.post("/create-payment")
async def create_payment(payment_request: CreatePaymentRequest):
    try:
        # Convert items to PayOS ItemData objects if present
        items = None
        if payment_request.items:
            items = [
                ItemData(
                    name=item.name,
                    quantity=item.quantity,
                    price=item.price
                ) for item in payment_request.items
            ]

        # Create PaymentData object
        payment_data = PaymentData(
            orderCode=payment_request.order_code,
            amount=payment_request.amount,
            description=payment_request.description,
            cancelUrl="https://your-domain.com/payment/cancel",
            returnUrl="https://your-domain.com/payment/return",
            items=items,
            buyerName=payment_request.buyer_name,
            buyerEmail=payment_request.buyer_email,
            buyerPhone=payment_request.buyer_phone,
            buyerAddress=payment_request.buyer_address,
            expiredAt=payment_request.expired_at
        )

        # Create payment link
        result = await payos_client.createPaymentLink(payment_data)
        return result.to_json()

    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.get("/payment/{order_id}")
async def get_payment_info(order_id: str):
    try:
        payment_info = await payos_client.getPaymentLinkInformation(order_id)
        return payment_info.to_json()
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.post("/cancel-payment/{order_id}")
async def cancel_payment(order_id: str, reason: Optional[str] = None):
    try:
        result = await payos_client.cancelPaymentLink(order_id, reason)
        return result.to_json()
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.post("/webhook")
async def payment_webhook(request: Request):
    try:
        # Get the raw webhook data
        webhook_body = await request.json()
        
        # Verify and process webhook data
        webhook_data = payos_client.verifyPaymentWebhookData(webhook_body)
        
        # Handle different webhook events based on webhook_data.code
        if webhook_data.code == "00":
            # Payment successful
            # Update your database or perform other actions
            pass
        
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))
```

## Usage Examples

### 1. Creating a Payment Link

```python
# Example request to create a payment link
payment_request = {
    "order_code": 12345,
    "amount": 1000000,
    "description": "Payment for Order #12345",
    "items": [
        {
            "name": "Product 1",
            "quantity": 1,
            "price": 500000
        },
        {
            "name": "Product 2",
            "quantity": 1,
            "price": 500000
        }
    ],
    "buyer_name": "John Doe",
    "buyer_email": "john@example.com",
    "buyer_phone": "0123456789"
}

# POST to http://your-domain/create-payment
```

### 2. Getting Payment Information

```python
# GET http://your-domain/payment/12345
```

### 3. Canceling a Payment

```python
# POST http://your-domain/cancel-payment/12345?reason=Customer requested cancellation
```

## Webhook Processing

The webhook endpoint will receive payment notifications from PayOS. Here's what the webhook data might look like:

```python
{
    "data": {
        "orderCode": 12345,
        "amount": 1000000,
        "description": "Payment for Order #12345",
        "accountNumber": "12345678",
        "reference": "REF123",
        "transactionDateTime": "2025-06-18T10:00:00Z",
        "paymentLinkId": "abc123",
        "code": "00",  # 00 means successful payment
        "desc": "Success",
        "currency": "VND"
    },
    "signature": "webhook_signature_here"
}
```

## Error Handling

The SDK throws `PayOSError` with specific error codes and messages. Common error scenarios:

- `NO_SIGNATURE`: Missing signature in webhook data
- `NO_DATA`: Missing data in webhook request
- `INVALID_SIGNATURE`: Invalid signature
- `DATA_NOT_INTEGRITY`: Data integrity check failed
- `WEBHOOK_URL_INVALID`: Invalid webhook URL
- `UNAUTHORIZED`: Invalid credentials
- `INTERNAL_SERVER_ERROR`: Server-side error

## Running the Application

Save the code in a file (e.g., `main.py`) and run it using uvicorn:

```bash
uvicorn main:app --reload
```

## Security Considerations

1. Always validate the webhook signature using `verifyPaymentWebhookData`
2. Store your PayOS credentials securely (use environment variables)
3. Implement proper error handling
4. Use HTTPS for all endpoints
5. Validate input data using Pydantic models

## Testing

You can use the provided test cases in the SDK to verify your integration:

```python
from payos.type import PaymentData, ItemData
import unittest

# See tests/test_payos.py and tests/test_types.py for example test cases
```

## API Documentation

Once running, access the auto-generated API documentation at:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
