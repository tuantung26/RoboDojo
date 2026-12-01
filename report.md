# RoboDojo — hướng dẫn đọc repo từ đầu đến cuối

RoboDojo là benchmark đánh giá policy điều khiển robot. Trong mô phỏng, nó dựng bài kiểm tra trong Isaac Sim, đưa ảnh và trạng thái robot cho policy, thực thi action rồi chấm điểm dựa trên trạng thái của scene. XPolicyLab là submodule tích hợp các model và nối chúng với benchmark.

Một **task** là định nghĩa bài kiểm tra. Một **layout** là một cấu hình cụ thể của scene cho task đó. Một **episode** là một lần policy thử hoàn thành task trên một layout. Một **batch** có thể chạy nhiều layout của cùng task trong nhiều môi trường mô phỏng song song.

## 1. Bản đồ repo

| Thư mục hoặc file | Vai trò |
|---|---|
| [README.md](README.md) | Tổng quan benchmark và tài liệu công khai |
| [scripts/](scripts/) | Cài đặt, tải asset, khởi chạy đánh giá, chạy nhiều task và tổng hợp kết quả |
| [src/eval_client/](src/eval_client/) | Điểm vào của simulator, vòng lặp đánh giá, lưu kết quả và phục hồi sau lỗi |
| [env_cfg/](env_cfg/) | Cấu hình simulator, scene, robot, camera và observation |
| [task/RoboDojo/](task/RoboDojo/) | Mỗi task có module Python và YAML. Python định nghĩa chỉ dẫn và luật chấm. YAML mô tả vật thể và cấu hình task |
| [env/](env/) | Các lớp môi trường và manager quản lý scene, robot, camera, observation, layout, điều khiển và chấm điểm |
| [utils/](utils/) | Đọc và ghi dữ liệu, xử lý cấu hình, phép biến đổi tọa độ và đường dẫn asset |
| [XPolicyLab/](XPolicyLab/) | Submodule chứa policy server, giao thức client/server, adapter, công cụ dữ liệu và huấn luyện tùy model |
| [third_party/](third_party/) | IsaacLab hỗ trợ mô phỏng và cuRobo hỗ trợ IK, lập quỹ đạo |
| [docker/](docker/) | Chạy trong container và kiểm tra môi trường |
| `Assets/`, `eval_result/` | Dữ liệu tải về và kết quả sinh ra khi chạy |

## 2. Chuẩn bị và khởi chạy

```mermaid
flowchart TD
    Setup["install.sh hoặc Dockerfile"] --> Runtime["Môi trường simulator và submodule"]
    Assets["init_assets.sh"] --> Input["Robot, vật thể, vật liệu, layout đánh giá"]
    CLI["robodojo.sh eval"] --> Launch["run_policy_eval.sh"]
    Launch --> Server["Khởi động policy server và chờ sẵn sàng"]
    Server --> Client["Khởi động eval_policy.sh"]
    Runtime --> Main["src/eval_client/main.py"]
    Input --> Main
    Client --> Main
    Main --> Episode["Dựng scene, chạy episode và ghi điểm"]
    Episode --> Report["robodojo.sh summarize"]
```

| Mục trong sơ đồ | Vai trò |
|---|---|
| `install.sh` hoặc `Dockerfile` | Chuẩn bị môi trường bằng script cài đặt hoặc bằng container. [Script cài đặt](scripts/install.sh) · [Hướng dẫn Docker](docker/README.md) |
| Môi trường simulator và submodule | Cung cấp Python, Isaac Sim và các thành phần repo cần để chạy, như IsaacLab và cuRobo. [Khai báo submodule](.gitmodules) |
| `init_assets.sh` | Tải bộ asset đánh giá vào `Assets/`. [Script tải asset](scripts/init_assets.sh) |
| Robot, vật thể, vật liệu, layout đánh giá | Dữ liệu để dựng scene. Layout xác định cách bố trí của một lần thử. |
| `robodojo.sh eval` | Nhận lựa chọn task, adapter, checkpoint và tham số chạy. [CLI](scripts/robodojo.sh) |
| `run_policy_eval.sh` | Chọn cổng và điều phối hai tiến trình policy server và simulator. [Script điều phối](scripts/internal/run_policy_eval.sh) |
| Khởi động policy server và chờ sẵn sàng | Mở server của adapter và đợi server sẵn sàng trước khi chạy simulator. |
| Khởi động `eval_policy.sh` | Chuẩn bị tham số simulator rồi gọi điểm vào Python. [Script chạy simulator](scripts/eval_policy.sh) |
| `src/eval_client/main.py` | Ghép cấu hình, tạo môi trường đánh giá và cấp các batch layout. [Điểm vào Python](src/eval_client/main.py) |
| Dựng scene, chạy episode và ghi điểm | Nạp layout, thực thi action của policy, kiểm tra kết quả và lưu điểm cùng video. [Vòng đánh giá](src/eval_client/eval_env.py#L771) |
| `robodojo.sh summarize` | Đọc kết quả đã lưu và tổng hợp thành bảng Markdown. [Script tổng hợp](scripts/internal/summarize_result.py) |


## 4. Vòng lặp điều khiển và chấm điểm

```mermaid
flowchart TD
    Reset["Reset scene và policy"] --> Obs["Đồng bộ camera và lấy observation"]
    Obs --> Adapter["Adapter chạy model hoặc gọi VLM"]
    Adapter --> Action["Trả một action hoặc chuỗi action"]
    Action --> Kind{"Định dạng action"}
    Kind -->|joint| Targets["Đích khớp và gripper"]
    Kind -->|ee| IK["IK chuyển pose đầu công tác thành đích khớp"]
    IK --> Targets
    Targets --> Sim["Xếp hàng đợi, nội suy và tiến vật lý"]
    Sim --> Score["RewardManager kiểm tra trạng thái scene"]
    Score --> Stop{"Episode kết thúc?"}
    Stop -->|Chưa| Next["Thực thi action còn lại hoặc lấy observation mới"]
    Next --> Action
    Next --> Obs
    Stop -->|Rồi| Save["Ghi kết quả và video"]
```

- **Observation.** [`ObsManager`](env/observation_manager/obs_manager.py) lấy ảnh camera đã đồng bộ, trạng thái robot và chỉ dẫn do [`DescManager`](env/description_manager/desc_manager.py) chuẩn bị. Gói tin có các trường như `vision`, `state`, `instruction` và metadata. `EvalEnv` thêm `env_idx` để ghép observation với đúng môi trường. Cấu hình mặc định có camera đầu và hai camera cổ tay.
- **Action.** Adapter có thể trả một chunk, tức một chuỗi action dự kiến thực thi theo thời gian. Với `joint`, một action X5 có 12 giá trị khớp và hai giá trị gripper. Với `ee`, mỗi tay có pose gồm vị trí và quaternion, cộng giá trị gripper. [`take_action_batch()`](src/eval_client/eval_env.py#L358) kiểm tra kiểu và kích thước, giải IK khi cần, chuyển thang gripper, rồi đưa lệnh vào [`ControlManager`](env/robot_manager/control_manager.py). Một action có thể đi qua nhiều bước vật lý.
- **Reward.** [`RewardManager`](env/reward_manager/reward_manager.py) và [`Func_Parser`](env/reward_manager/func_parser.py) đánh giá scene bằng các truy vấn như vật có nằm trong hộp, các khối có xếp chồng hay tay đã về vị trí gốc. Task đăng ký điều kiện qua `run_reward()` và có thể đăng ký điểm tiến độ qua `get_score()`. Episode dừng khi đạt điều kiện thành công, hết ngân sách action hoặc bị đánh dấu thất bại.
- **Ví dụ.** [`stack_blocks`](task/RoboDojo/tasks/stack_blocks.py) cho tối đa 550 action. Điều kiện thành công yêu cầu ba khối xếp chồng và các tay về vị trí gốc. Mốc tiến độ cho hai khối xếp chồng với gripper mở là 15 điểm. Một episode có thể đạt điểm tiến độ dù chưa hoàn thành task.

### Từ model đến hàng đợi điều khiển

```mermaid
flowchart TD
    Obs["Observation từ simulator"]
    Obs --> VLA["VLA · SmolVLA<br/>Dự đoán chuỗi action"]
    Obs --> VLM["VLM · GPT-6 Astra<br/>Gọi move_eef để chọn pose đích"]
    Obs --> WAM["WAM · FastWAM / X-WAM<br/>Dự đoán action"]
    VLM --> Plan["cuRobo lập quỹ đạo khớp"]
    VLA --> Chunk["Action chunk · chuỗi mục tiêu"]
    Plan --> Chunk
    WAM --> Chunk
    Chunk --> Take["take_action() / take_action_batch()<br/>Nhận từng action, giải IK nếu là ee"]
    Take --> Interp["Nội suy một action thành nhiều lệnh vật lý"]
    Interp --> Queue["Hàng đợi riêng cho từng env<br/>Lệnh vào trước được lấy trước"]
    Queue --> Step["Isaac Sim lấy từng lệnh và tiến một bước vật lý"]
```

## 5. XPolicyLab và cấu trúc adapter

Trong checkout đã rà, [`XPolicyLab/policy/`](XPolicyLab/policy/) có 70 thư mục adapter tính cả `demo_policy`. Các điểm vào cấp adapter là `eval.sh`, `deploy.yml`, `model.py` và `deploy.py`. Các file huấn luyện, tiền xử lý dữ liệu và mã model trong thư mục con tùy adapter.

| File | Ai gọi và để làm gì |
|---|---|
| `eval.sh` và các script setup | Khởi động hoặc chuẩn bị môi trường cho policy server và simulator |
| `deploy.yml` | Cấu hình giao thức, kiểu action, checkpoint và batch tùy adapter |
| `model.py` | [`setup_policy_server.py`](XPolicyLab/setup_policy_server.py) import class `Model`. [`ModelTemplate`](XPolicyLab/model_template.py) mô tả các hàm thường gặp như `update_obs()`, `get_action()` và `reset()` |
| `deploy.py` | [`EvalEnv`](src/eval_client/eval_env.py#L287) gọi `eval_one_episode()` hoặc `eval_one_episode_batch()`. Adapter điều phối nhịp lấy observation và thực thi action |
| `policy.py` | File nội bộ. Astra dùng nó để định nghĩa phần riêng của agent EEF |

Với ACT hoặc SmolVLA, adapter thường gửi observation qua WebSocket, chạy model phía server và nhận chuỗi action. Hai adapter cùng nhóm vẫn có thể khác ở tiền xử lý, lịch sử ảnh, số action thực thi mỗi lượt và hỗ trợ batch. Spark_0 là ví dụ có logic riêng về lịch sử observation và nhịp thực thi. Trong 70 adapter đã rà, chỉ Astra có `policy.py` ngay ở cấp thư mục adapter. [ACT](XPolicyLab/policy/ACT/model.py) · [SmolVLA](XPolicyLab/policy/SmolVLA/model.py) · [Spark_0](XPolicyLab/policy/Spark_0/deploy.py)

**Ba lựa chọn độc lập.** `--policy-dir` chọn adapter. VLA (*vision-language-action*) và VLM (*vision-language model*) mô tả cách tạo quyết định. Một VLA như SmolVLA dự đoán chuỗi action, còn VLM trong Astra chọn tool rồi adapter lập đường. `joint` và `ee` là hai dạng action mà simulator nhận. Ngay giữa các VLM, adapter có thể chọn backend, prompt, schema tool và cách biến tool thành action khác nhau. Lớp cơ sở của Astra minh họa tool `move_joints`, còn lớp EEF dùng `move_eef`. [Schema lớp cơ sở](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L823)

### Ví dụ xuyên suốt: GPT-6 Astra Direct EEF

Astra chạy vòng lặp VLM trong tiến trình simulator. [`model.py`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/model.py) phía policy server là lớp giữ chỗ. Nhánh này gửi ảnh và trạng thái tới VLM, nhận tool call rồi lập quỹ đạo tại simulator.

| Bước | File và chức năng |
|---|---|
| **1. Tạo agent** | [`deploy.py`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/deploy.py#L41) tạo `EefAgentPolicy` và truyền callback planner. [`EefAgentPolicy.__init__()`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L70) gọi `super().__init__()` để [lớp cha](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1065) chuẩn bị client, tool và trạng thái agent. |
| **2. Khai báo tool** | Lớp cha gán `self._tools = self._build_tools(action_spec)`. [Hàm `_build_tools()` của lớp con](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L115) cung cấp `move_eef(targets, note)` và dùng lại `give_up(reason, hindsight)`. |
| **3. Gọi VLM** | [`inspect/deploy.py`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/deploy.py#L619) gọi `policy.act(observation)`. Trong [`inspect/policy.py`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1201), dòng `response = self._client.complete(self._messages, self._tools)` gửi hội thoại, observation và schema tool tới VLM. |
| **4. Đọc phản hồi** | [`act()`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1245) lấy tên tool, parse JSON arguments và chuyển lệnh chuyển động sang `self._handle_motion()`. `give_up` đi qua đường yêu cầu dừng của lớp cha. |
| **5. Lập đường và tạo action** | [`_handle_motion()` ở file ngoài](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L292) kiểm tra target, ghép với pose hiện tại, gọi [callback planner](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/deploy.py#L18) để lấy đường khớp từ [cuRobo](env/planner_manager/curobo_planner.py#L153), rồi tạo `ActionChunk`. Nếu planner báo pose không tới được, vòng lặp trả phản hồi để VLM chọn pose khác. |
| **6. Thực thi** | [`inspect/deploy.py`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/deploy.py#L648) gửi từng action qua `TASK_ENV.take_action()`. Từ đây RoboDojo điều khiển robot và chấm điểm theo vòng lặp chung. |

**Vì sao có hai file `policy.py`?** `inspect/policy.py` định nghĩa lớp cha `JointAgentPolicy` và vòng lặp chung `act()`. `policy.py` bên ngoài định nghĩa lớp con `EefAgentPolicy`. **Ghi đè** là lớp con định nghĩa lại một hàm cùng tên. Khi vòng lặp lớp cha gọi `self._handle_motion()`, `self` là đối tượng `EefAgentPolicy`, nên Python chọn phiên bản của lớp con.

**Ví dụ một tool call.** Với `targets={"left_z": 0.28}`, Astra lấy pose điểm gắp hiện tại, đổi tọa độ tuyệt đối `z` của tay trái thành 0,28 m và giữ các thành phần bỏ qua. Nếu lập đường được, cuRobo trả chuỗi waypoint khớp. Vì simulator nhận waypoint khớp, adapter Astra đặt `action_type: joint` dù VLM đề xuất mục tiêu Cartesian. [Cấu hình Astra](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/deploy.yml)

### Schema tool và giao diện action của robot

Hai schema dưới đây là phần `parameters` mà agent gửi cho VLM, lược phần mô tả.

```json
{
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
```

Đây là tham số của `move_eef`. `targets` có thể dùng các tiền tố `left_` và `right_` với `x`, `y`, `z`, `pitch_deg`, `roll_deg`, `yaw_deg` và `gripper`. Tọa độ là vị trí tuyệt đối trong scene, tính bằng mét. Góc tính bằng độ từ tư thế gắp thẳng xuống. Adapter kiểm tra tên trường, số hữu hạn và giới hạn từng trường khi chạy. Nếu yêu cầu cả pose lẫn gripper, planner tạo pha di chuyển tay trước rồi mới điều khiển gripper. [Schema và xử lý `move_eef`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/policy.py#L115) · [Tên các trường](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/pose.py#L64)

```json
{
  "type": "object",
  "properties": {
    "reason": { "type": "string" },
    "hindsight": { "type": "string" }
  },
  "required": ["reason", "hindsight"]
}
```

Đây là tham số của `give_up`. Model gửi lý do dừng và nhận xét về lần thử. RoboDojo tự xác nhận thành công từ trạng thái mô phỏng. [Schema `give_up`](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L857)

Hai tay X5 có **14 trường mục tiêu khả dụng** trong `move_eef`. Một action `joint` cũng có **14 giá trị**, gồm 12 góc khớp và hai giá trị gripper. Action `ee` của simulator có **16 giá trị**, gồm hai pose vị trí và quaternion, cộng hai giá trị gripper. Khi task thêm Franka hỗ trợ, cả schema tool lẫn số giá trị action do policy gửi vẫn dành cho hai tay X5. Nếu tích hợp một robot mới làm tay đích, cần xem lại số khớp, khả năng gripper, giới hạn vùng với tới và hiệu chỉnh điểm gắp. [Kích thước action X5](env_cfg/robot/_robot_info.json) · [Xử lý lệnh và tay hỗ trợ](src/eval_client/eval_env.py#L358)

### Cấu hình API để chạy GPT-6 Astra

API được cấu hình bằng biến môi trường trên **máy và trong tiến trình chạy simulator**. `inspect/deploy.py` đọc môi trường rồi truyền vào agent, còn `inspect/policy.py` chọn client và đọc cấu hình API. `deploy.yml` giữ cấu hình adapter cho harness, gồm `action_type: joint` và `eval_batch: false`. [Đọc biến môi trường](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/deploy.py#L531) · [Cấu hình client API](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L244) · [Cấu hình adapter](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/deploy.yml)

| Biến | Dùng để làm gì |
|---|---|
| `ARK_API_KEY` | Key cho endpoint tương ứng. Client mặc định còn đọc `ARK_API_KEY_BACKUP` nếu có |
| `L4_INSPECT_PLANNER` | Mặc định `astra`, chọn model ID `gpt-6-astra`. Giá trị khác có sẵn là `gpt55` |
| `L4_INSPECT_BASE_URL` | Ghi đè endpoint khi bên cấp key yêu cầu |
| `L4_INSPECT_MODEL`, `L4_INSPECT_API_STYLE`, `L4_INSPECT_API_VERSION` | Ghi đè model ID, kiểu API hoặc phiên bản API tùy endpoint |

Ví dụ từ thư mục gốc bằng Bash, khi đã cài môi trường `uv`, tải asset và có key phù hợp:

```bash
export ROBODOJO_ROOT="$PWD"
export L4_INSPECT_PLANNER=astra
read -rsp 'API key: ' ARK_API_KEY
echo
export ARK_API_KEY

bash XPolicyLab/policy/GPT_6_Astra_Direct_EEF/run_fixed_layout.sh \
  0 0 general_pickup uv
```

Lệnh chọn layout 0 và GPU mô phỏng 0. Cấu hình này dùng API để inference. `no-checkpoint` là giá trị quy ước nếu chạy qua `eval.sh`. [Hướng dẫn của adapter](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/README.md#L28)

### Tích hợp Gemma 4 hoặc một model mới

- **Gemma 4 làm VLM thay GPT.** Có thể giữ một folder và dùng lại prompt, tool schema, planner và vòng thực thi EEF. Nếu endpoint phục vụ Gemma tương thích với client hiện tại về ảnh, tool và định dạng phản hồi, ghi đè `L4_INSPECT_MODEL` và các biến endpoint có thể đủ. Checkout chỉ chấp nhận `astra` và `gpt55` trong `L4_INSPECT_PLANNER`. [Kiểm tra giá trị planner](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L229)
- **Khi backend cần giao diện khác.** Thêm client có phương thức `complete(messages, tools)`, rồi truyền qua `client=...` cho `EefAgentPolicy` tại `_policy_factory()`. Client chuẩn hóa phản hồi về `choices[0].message.tool_calls`, với tên tool và `function.arguments` là chuỗi JSON. Nếu thêm preset `gemma4`, cập nhật bước đọc cấu hình planner vì lớp cha vẫn chạy bước này khi nhận client tùy chỉnh. Folder adapter riêng hữu ích nếu cần chọn tên riêng qua CLI và ghi kết quả dưới tên policy riêng. Folder đó có thể dùng lại logic EEF. [Điểm nhận client](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/inspect/policy.py#L1065) · [Factory](XPolicyLab/policy/GPT_6_Astra_Direct_EEF/deploy.py#L41)
- **Gemma 4 làm backbone bên trong một VLA.** Mã Gemma4 dưới StarVLA nằm ở tầng model. Điểm vào benchmark vẫn là adapter `StarVLA`. Với một VLA mới dự đoán action, phần tích hợp cần nạp checkpoint, chuẩn hóa observation và chuyển đầu ra về action RoboDojo. [Gemma4 trong StarVLA](XPolicyLab/policy/StarVLA/source_starvla/starVLA/model/modules/vlm/Gemma4.py)

## 6. Kết quả và khôi phục

Kết quả nằm dưới:

```text
eval_result/RoboDojo/<task>/<policy>/<config>/<seed>_<additional_info>/<run_id>/
```

- [`EvalEnv.run_eval()`](src/eval_client/eval_env.py#L771) ghi `_result.json` với số episode, tỷ lệ thành công, điểm tổng và chi tiết theo layout. `success_rate` trong JSON dùng tỷ lệ 0–1. Điểm từng episode lưu theo thang chuẩn hóa, với điểm thành công là 1,0. Điểm tổng là trung bình nhân 100.
- Video được stream theo camera. Khi episode được ghi nhận, file video được hoàn tất với hậu tố `success` hoặc `fail`.
- Khi monitor phát hiện PhysX hỏng cục bộ, vòng lặp có thể bỏ layout lỗi và lấy layout thay thế. Với lỗi nghiêm trọng, [`main.py`](src/eval_client/main.py#L211) và [`eval_policy.sh`](scripts/eval_policy.sh#L146) có đường khởi động lại với cùng run ID. Manifest giúp khôi phục bộ đếm và bỏ qua layout đã hoàn tất hoặc bị loại.
- [`summarize_result.py`](scripts/internal/summarize_result.py) đọc các kết quả đã ghi để tổng hợp theo policy, task, seed và nhóm năng lực. Nó cũng kiểm tra video cho những run được chọn.

## 7. Thứ tự đọc code cho người mới

1. Đọc [README](README.md) và [CLI](scripts/README.md) để biết repo nhận gì và tạo gì.
2. Mở [`main.py`](src/eval_client/main.py#L254) để theo cấu hình và vòng lặp batch, rồi mở [`EvalEnv`](src/eval_client/eval_env.py#L43) để theo episode.
3. Chọn một task cụ thể như [`stack_blocks.py`](task/RoboDojo/tasks/stack_blocks.py) và [YAML tương ứng](task/RoboDojo/config/stack_blocks.yml). Theo chỉ dẫn, đối tượng, luật thành công và điểm tiến độ.
4. Chọn adapter. Bắt đầu ở `deploy.py` để biết episode được điều phối ra sao, rồi lần sang `model.py` hoặc lớp agent thực tế. Với Astra, theo `_policy_factory()` → `act()` → `_handle_motion()` → `take_action()`.
5. Từ `take_action()`, lần xuống `ControlManager`, `RobotManager` và bước vật lý. Quay lên `run_eval()` để thấy kết quả được lưu và tổng hợp.

Phạm vi của report là repo RoboDojo và các điểm nối với submodule trong checkout. Các luồng được đối chiếu tĩnh qua mã nguồn và adapter đại diện. Report chưa xác minh từng model bằng một lượt chạy Isaac Sim.
