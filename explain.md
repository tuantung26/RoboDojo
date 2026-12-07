# Một lượt chạy GPT-6 Astra trong RoboDojo

## Vòng lặp hành động

```mermaid
flowchart TD
    Start["Bắt đầu: dựng scene và reset robot"] --> Obs["Lấy ảnh và trạng thái robot"]
    Obs --> Agent["GPT-6 chọn tool"]
    Agent -->|"give_up"| Stop["Dừng lần thử"]
    Agent -->|"move_eef"| Act["Lập quỹ đạo và thực thi trong sim"]
    Act --> Check{"Simulator xác nhận hoàn thành?"}
    Check -->|"Có"| Success["Success"]
    Check -->|"Chưa, còn lượt"| Obs
    Check -->|"Chưa, hết lượt"| Stop
```

## Dữ liệu đi qua các bước

```mermaid
flowchart LR
    Sim["Isaac Sim"] --> Obs["Ảnh RGB + trạng thái robot"]
    Obs --> Prompt["System prompt + mục tiêu + lịch sử + schema tool"]
    Prompt --> GPT["GPT-6 Astra"]
    GPT --> Call["Tool call + tham số"]
    Call --> Handler["Python kiểm tra và dựng pose"]
    Handler --> Planner["cuRobo tính đường khớp"]
    Planner --> Sim
```

## 1. INPUT

Simulator đã dựng scene, đặt ba bát trên bàn và đưa hai tay về tư thế ban đầu. Vòng lặp phía simulator gọi `TASK_ENV.get_obs()`. Hàm `_observation()` của adapter gom dữ liệu vào một đối tượng `Observation`.

| Dữ liệu | GPT-6 Astra nhận được gì? |
|---|---|
| **Ảnh** | Ảnh RGB từ camera nhìn bàn `cam_head` và hai camera cổ tay `cam_left_wrist`, `cam_right_wrist` theo cấu hình mặc định. Mỗi ảnh được gắn tên camera và gửi dưới dạng JPEG trong message. Model ước lượng vị trí bát từ ảnh RGB. |
| **Trạng thái đầu gắp** | Với mỗi tay, agent hiển thị `x, y, z` của điểm gắp trong hệ tọa độ scene, ba góc `pitch_deg, roll_deg, yaw_deg` từ tư thế gắp thẳng xuống, và độ mở `gripper`. Hai tay có tổng cộng 14 trường. |
| **Trạng thái khớp** | Sáu góc khớp mỗi tay, tính bằng radian. Chúng cung cấp ngữ cảnh cho model. Tool chuyển động của adapter này nhận mục tiêu điểm gắp. |
| **Chỉ dẫn và số bước còn lại** | Task cho chỉ dẫn ngắn `Stack the three bowls together.` Observation còn mang số bước thực thi action mà môi trường còn cho phép. Sau một chuyển động, message có thể thêm thông tin điểm gắp thực tế lệch bao nhiêu so với mục tiêu trước đó. |

Agent nhận pose của **robot** và tự suy ra vị trí **bát** từ ảnh. Adapter này không gửi ảnh depth hoặc cung cấp tool để truy vấn tọa độ vật thể.

[Đọc observation](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/deploy.py#L133) · [Cấu hình camera](env_cfg/camera/camera_config.yml) · [Định dạng state EEF](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L188) · [Ghép ảnh vào message](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1408)

## 2. PROMPT


1. **System prompt.** Agent được giới thiệu là đang điều khiển embodiment `robodojo-arx-x5`. Prompt hướng dẫn đọc RGB và trạng thái robot, ước lượng mục tiêu trong hệ tọa độ scene, trả đúng một tool call mỗi lượt và kiểm tra kết quả ở observation tiếp theo. Prompt còn nêu ngân sách và ghi chú về robot, hệ tọa độ, hướng đầu gắp và gripper.
2. **Mục tiêu của episode.** Một user message chứa `Goal: Stack the three bowls together.` Mặc định, agent nối thêm `TASK RECIPE` từ file `stack_bowls.md`, gồm mô tả bài và tiêu chí hoàn thành. Vì vậy chỉ dẫn ngắn do task sinh và recipe đi qua hai nguồn riêng.
3. **Observation hiện tại.** Một user message chứa state dạng chữ, số bước còn lại, tên các camera và ảnh. Ở lượt sau, request còn có lịch sử tool call và tool result từ các lượt trước.
4. **Schema tool.** Hai schema được truyền riêng qua tham số `tools` của client. Schema mô tả tên tool, tham số, đơn vị và cách đặt mục tiêu.

Trong `inspect/policy.py`, lời gọi tương đương `result = llm(input)` là:

```python
response = self._client.complete(self._messages, self._tools)
```

GPT-6 suy luận **nên di chuyển tay nào, đến đâu, theo hướng nào và mở hay đóng kẹp** dựa trên dữ liệu trong request. Phản hồi mà vòng lặp dùng là một tool call gồm tên tool và tham số.

[System prompt](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L163) · [Ghép mục tiêu và recipe](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L889) · [Recipe xếp bát](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/recipes/stack_bowls.md) · [Lời gọi model](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1201)

### TOOL SCHEMA

```json
[
  {
    "type": "function",
    "function": {
      "name": "move_eef",
      "parameters": {
        "type": "object",
        "properties": {
          "targets": {
            "type": "object",
            "additionalProperties": { "type": "number" }
          },
          "note": { "type": "string" }
        },
        "required": ["targets", "note"]
      }
    }
  },
  {
    "type": "function",
    "function": {
      "name": "give_up",
      "parameters": {
        "type": "object",
        "properties": {
          "reason": { "type": "string" },
          "hindsight": { "type": "string" }
        },
        "required": ["reason", "hindsight"]
      }
    }
  }
]
```

## 3. Ví dụ vài lượt tool call khi xếp bát

Giả sử ảnh cho thấy một bát rời ở phía tay trái và một bát có thể dùng làm đáy. 
Ở lượt đầu, model chọn đưa kẹp mở tới phía trên vành bát. Dưới đây là **lời gọi cụ thể trong phản hồi của GPT-6**, nằm ở `choices[0].message.tool_calls`. Schema ở trên quy định dạng của tham số, còn lời gọi này điền giá trị cho một chuyển động:

```json
{
  "tool_calls": [
    {
      "id": "call_1",
      "type": "function",
      "function": {
        "name": "move_eef",
        "arguments": "{\"targets\":{\"left_x\":-0.18,\"left_y\":-0.08,\"left_z\":0.94,\"left_gripper\":1.0},\"note\":\"Approach above the loose bowl rim with the gripper open.\"}"
      }
    }
  ]
}
```

`arguments` là **chuỗi JSON**. Sau khi chạy `json.loads()`, agent nhận object có `targets` và `note`, đúng hai trường mà `function.parameters.required` trong schema `move_eef` yêu cầu.


## 4. Từ tool call đến action khớp

```mermaid
flowchart TD
    A["GPT-6 trả move_eef + targets"] --> B["act() đọc JSON → _handle_motion() kiểm tra targets và dựng pose đích"]
    B --> C["cuRobo plan_path() → quỹ đạo, mỗi waypoint gồm 6 góc khớp tay X5"]
    C -->|"Tìm được đường"| D["ActionChunk → các waypoint khớp rồi đến lệnh kẹp nếu có"]
    C -->|"Không tìm được đường"| R["Trả lỗi để GPT-6 chọn mục tiêu khác"]
    D --> E["take_action() → nội suy, xếp hàng đợi và thực thi trong Isaac Sim"]
    E --> F["Ảnh RGB và trạng thái mới → lượt GPT-6 tiếp theo nếu task còn chạy"]
```

## 5. Khi nào vòng lặp dừng?

- **Hoàn thành task.** Simulator kiểm tra trạng thái scene sau các action. Với `stack_bowls`, code kiểm tra ba bát xếp chồng, đều ngửa, bát dưới cùng gần thẳng đứng và các tay đã về pose gốc. Ngay khi môi trường báo episode đã kết thúc, vòng thực thi có thể dừng giữa chunk. Tool schema hiện tại gồm `move_eef` và `give_up`. Việc xác nhận thành công đến từ simulator.
- **Model chọn dừng.** `give_up` được chuyển thành action giữ trạng thái hiện tại, kèm cờ `request_stop`. Vòng thực thi đọc cờ và kết thúc lượt chạy.
- **Hết ngân sách.** Adapter mặc định có tối đa 100 lần gọi VLM, chỉnh được qua `L4_INSPECT_MAX_LLM_CALLS`. Task `stack_bowls` đặt giới hạn 800 action môi trường. Một lần gọi `move_eef` thành công có thể tạo nhiều action, nên hai bộ đếm giảm với nhịp khác nhau.

[Điều kiện hoàn thành xếp bát](task/RoboDojo/tasks/stack_bowls.py#L19) · [Giới hạn action](task/RoboDojo/tasks/stack_bowls.py#L9) · [Ngân sách VLM](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1187) · [Cờ dừng từ tool](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1519) · [Kiểm tra kết thúc](src/eval_client/eval_env.py#L841)


