# Bài 3: Phân tích chi phí AI

## 1. Token mỗi ngày

10.000 hóa đơn/ngày: - Input: `10.000 × 1.500 = 15M token` - Output:
`10.000 × 500 = 5M token` - Tổng: **20M token/ngày**

## 2. Mô hình A --- DeepSeek Chat

Input: `15 × $0.14 = $2.10/ngày`

Output: `5 × $0.28 = $1.40/ngày`

**Tổng = \$3.50/ngày = \$105/tháng (30 ngày).**

## 3. Mô hình B --- OpenRouter + Gemini 2.5 Flash

Input: `15 × $0.075 = $1.125/ngày`

Output: `5 × $0.30 = $1.50/ngày`

**Tổng = \$2.625/ngày = \$78.75/tháng.**

## 4. B khi có retry

Retry tăng 5% input:

`15M × 5% = 0.75M` → Input thực tế = **15.75M**.

Input cost: `15.75 × $0.075 = $1.18125`

Output cost: `$1.50`

**Tổng = \$2.68125/ngày ≈ \$80.44/tháng.**

B tiết kiệm: `$105 - $80.44 ≈ $24.56/tháng`, tương đương khoảng
**23,39%**.

## 5. Trade-off kiến trúc

  Tiêu chí                A --- Direct API   B --- Aggregator
  ----------------------- ------------------ ----------------------
  Chi phí/tháng           \$105              **\$80,44** có retry
  Latency                 Có lợi thế         Có thể cao hơn
  Đổi model               Khó hơn            **Dễ hơn**
  Model lock-in           Cao hơn            **Thấp hơn**
  Aggregator dependency   Không              Có
  Debug/SLA               Đơn giản hơn       Nhiều tầng phụ thuộc
  Multi-model             Hạn chế            **Tốt**

## 6. Lựa chọn

**B** phù hợp nếu ưu tiên chi phí và linh hoạt model. **A** đáng cân
nhắc nếu workload production-critical và Direct API có SLA/latency/độ ổn
định tốt hơn đáng kể.

Nên xây abstraction layer:

``` text
Invoice System
      ↓
AI Service Interface
      ↓
Provider Adapter
   ↙          ↘
Direct API   Aggregator
```

## Kết luận

Theo dữ liệu đề bài, **B rẻ hơn khoảng 23,39% sau retry**. Quyết định
lâu dài cần xét thêm SLA, latency, availability, rate limit và chất
lượng JSON extraction.
