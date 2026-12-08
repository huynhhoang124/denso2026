# AGENTS.md: D3 Chain Impact Propagation (DENSO Factory Hacks 2026)

App Streamlit mô phỏng sự cố lan theo từng phút trên dây chuyền và xếp hạng các phương án xử lý. Bản online: denso-d3.streamlit.app, tự deploy từ `main`.

## Quy tắc chung
- Trả lời và viết tài liệu bằng tiếng Việt. Đọc `HANDOFF.md` và `IDEA.md` trước khi làm.
- Chỉ dùng pandas, networkx, streamlit, plotly, pyyaml, pytest. Không thêm DB, Neo4j hay LLM.

## Thư mục
- `demo/`: `app.py` (UI), `engine.py`, `scenarios.py`, `config.yaml` (dây chuyền giả định), `giao_dien.py`, `tests/`.
- `demo/long_tieng.py`, `demo/quay_video.py`: công cụ làm video.
- `.streamlit/config.toml`: theme tối, phải nằm ở gốc repo.
- `build/`: file lồng tiếng sinh ra (gitignored).

## Lệnh (chạy từ gốc repo)
```powershell
python -m pip install -r demo/requirements.txt pytest
python -m pytest -q demo
python -m streamlit run demo/app.py    # cổng 8501
```
CI (`.github/workflows/tests.yml`) chạy pytest trên Python 3.10 và 3.12 cho mọi push và PR.

## Cẩn thận
- Mỗi assert trong test ứng với một con số trong `IDEA.md`. Nếu mô phỏng lệch tài liệu, KHÔNG sửa engine cho khớp. Dùng `xfail(strict=True)` hoặc sửa tài liệu, và ghi lại lý do.
- Streamlit chỉ hot-reload `app.py`. Sửa engine, scenarios hoặc config thì phải khởi động lại.
- Push lên `main` sẽ cập nhật bản online ngay, nên phải hỏi trước khi push.
- `.gitattributes` ép CRLF cho `*.bat`. File mp4 và docx lớn ở gốc repo: không sửa, không đổi tên.
