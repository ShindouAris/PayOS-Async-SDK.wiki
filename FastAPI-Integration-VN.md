# Hướng Dẫn Tích Hợp FastAPI

Hướng dẫn này trình bày cách tích hợp PayOS-Async-SDK với FastAPI để xây dựng hệ thống xử lý thanh toán.

## Yêu Cầu

- Python 3.7+
- FastAPI
- PayOS-Async-SDK
- Uvicorn (ASGI server)

## Cài Đặt

```bash
pip install fastapi uvicorn payos-async
```

## Thiết Lập Cơ Bản

Dưới đây là ví dụ hoàn chỉnh về cách tích hợp PayOS với FastAPI:

```python
from fastapi import FastAPI, HTTPException, Request
from payos import PayOS, PaymentData, ItemData
from typing import List, Optional
from pydantic import BaseModel

app = FastAPI()

# Khởi tạo client PayOS
payos_client = PayOS(
    client_id="your_client_id",
    api_key="your_api_key",
    checksum_key="your_checksum_key"
)

# Model Pydantic để kiểm tra dữ liệu đầu vào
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
        # Chuyển đổi items sang dạng ItemData của PayOS nếu có
        items = None
        if payment_request.items:
            items = [
                ItemData(
                    name=item.name,
                    quantity=item.quantity,
                    price=item.price
                ) for item in payment_request.items
            ]

        # Tạo đối tượng PaymentData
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

        # Tạo link thanh toán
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
        # Lấy dữ liệu webhook gốc
        webhook_body = await request.json()
        
        # Xác thực và xử lý dữ liệu webhook
        webhook_data = payos_client.verifyPaymentWebhookData(webhook_body)
        
        # Xử lý các sự kiện webhook dựa trên webhook_data.code
        if webhook_data.code == "00":
            # Thanh toán thành công
            # Cập nhật database hoặc thực hiện các hành động khác
            pass
        
        return {"status": "success"}
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))
```

## Ví Dụ Sử Dụng

### 1. Tạo Link Thanh Toán

```python
# Ví dụ request tạo link thanh toán
payment_request = {
    "order_code": 12345,
    "amount": 1000000,
    "description": "Thanh toán đơn hàng #12345",
    "items": [
        {
            "name": "Sản phẩm 1",
            "quantity": 1,
            "price": 500000
        },
        {
            "name": "Sản phẩm 2",
            "quantity": 1,
            "price": 500000
        }
    ],
    "buyer_name": "Nguyễn Văn A",
    "buyer_email": "nguyenvana@example.com",
    "buyer_phone": "0123456789"
}

# Gửi POST tới http://your-domain/create-payment
```

### 2. Lấy Thông Tin Thanh Toán

```python
# Gửi GET tới http://your-domain/payment/12345
```

### 3. Hủy Thanh Toán

```python
# Gửi POST tới http://your-domain/cancel-payment/12345?reason=Khách hàng yêu cầu hủy
```

## Xử Lý Webhook

Endpoint webhook sẽ nhận thông báo thanh toán từ PayOS. Dữ liệu webhook mẫu:

```python
{
    "data": {
        "orderCode": 12345,
        "amount": 1000000,
        "description": "Thanh toán đơn hàng #12345",
        "accountNumber": "12345678",
        "reference": "REF123",
        "transactionDateTime": "2025-06-18T10:00:00Z",
        "paymentLinkId": "abc123",
        "code": "00",  # 00 nghĩa là thanh toán thành công
        "desc": "Thành công",
        "currency": "VND"
    },
    "signature": "webhook_signature_here"
}
```

## Xử Lý Lỗi

SDK sẽ trả về `PayOSError` với mã lỗi và thông báo cụ thể. Một số trường hợp lỗi phổ biến:

- `NO_SIGNATURE`: Thiếu chữ ký trong dữ liệu webhook
- `NO_DATA`: Thiếu dữ liệu trong request webhook
- `INVALID_SIGNATURE`: Chữ ký không hợp lệ
- `DATA_NOT_INTEGRITY`: Dữ liệu không toàn vẹn
- `WEBHOOK_URL_INVALID`: URL webhook không hợp lệ
- `UNAUTHORIZED`: Sai thông tin xác thực
- `INTERNAL_SERVER_ERROR`: Lỗi phía server

## Chạy Ứng Dụng

Lưu mã nguồn vào file (ví dụ: `main.py`) và chạy bằng uvicorn:

```bash
uvicorn main:app --reload
```

## Lưu Ý Bảo Mật

1. Luôn xác thực chữ ký webhook bằng `verifyPaymentWebhookData`
2. Lưu thông tin xác thực PayOS an toàn (nên dùng biến môi trường)
3. Xử lý lỗi hợp lý
4. Sử dụng HTTPS cho tất cả endpoint
5. Kiểm tra dữ liệu đầu vào bằng Pydantic

## Kiểm Thử

Bạn có thể sử dụng các test case có sẵn trong SDK để kiểm tra tích hợp:

```python
from payos.type import PaymentData, ItemData
import unittest

# Xem ví dụ trong tests/test_payos.py và tests/test_types.py
```

## Tài Liệu API

Sau khi chạy, truy cập tài liệu API tự động tại:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`
