# Đáp Án Bài Tập

## Exercise 2: Tools và Knowledge Base

Đã hoàn thành trong `exercise_2_tools.py`:

- Thêm entry `labor_law` vào `LEGAL_KNOWLEDGE`.
- Tạo tool `check_statute_of_limitations(case_type: str)`.
- Thêm tool mới vào danh sách `tools`.
- Thêm nhánh xử lý tool call cho `check_statute_of_limitations`.

Chạy kiểm tra:

```bash
uv run python exercises/exercise_2_tools.py
```

## Exercise 4: Multi-Agent với Privacy Agent

Đã hoàn thành trong `exercise_4_multiagent.py`:

- Thêm `privacy_analysis` vào shared state.
- Implement `privacy_agent`.
- Thêm conditional routing dựa trên các từ khóa `data`, `privacy`, `gdpr`, `dữ liệu`, `rò rỉ`.
- Thêm `privacy_agent` vào graph.
- Nối `privacy_agent` tới `aggregate_results`.
- Thêm phần phân tích bảo vệ dữ liệu vào báo cáo tổng hợp.

Chạy kiểm tra:

```bash
uv run python exercises/exercise_4_multiagent.py
```
