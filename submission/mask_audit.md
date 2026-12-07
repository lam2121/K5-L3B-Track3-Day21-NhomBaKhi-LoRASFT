# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

Tokenizer `Qwen/Qwen3-0.6B` ở revision `c1899de289a04d12100db370d81485cdf75e47ca`, chạy với `transformers==5.26.0`.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Ở quyết định thứ 3 của task `A-0002`, chế độ `decision` tính loss trên 37/1194 token (3,1%), gồm lệnh gọi `assign_vehicle` và token kết thúc `<|im_end|>`.
Kết quả `find_vehicles` cho biết những xe nào có thể dùng, nên `<tool_response>` được giữ trong ngữ cảnh và được che khỏi loss để model học cách chọn xe dựa trên dữ liệu công cụ.
Prompt inference khớp phần đầu của row train nên model học sinh quyết định từ đúng ngữ cảnh nó sẽ nhận khi chạy, kể cả block `<think>` rỗng mà chat template thêm vào.
Chế độ `everything` tính loss trên cả 1194 token, gồm cả `<tool_response>`, nên model cũng bị yêu cầu dự đoán dữ liệu do môi trường trả về.
