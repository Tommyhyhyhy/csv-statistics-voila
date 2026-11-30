# csv-statistics-voila

Ứng dụng thống kê CSV bằng ipywidgets + Voilà, triển khai trên Render.

## Chạy cục bộ
```
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python build_notebook.py
voila app.ipynb
```
Upload `sample_data.csv` để thử.

## Render
- Build: `python -m pip install --upgrade pip && pip install -r requirements.txt && python build_notebook.py`
- Start: `voila app.ipynb --no-browser --Voila.ip=0.0.0.0 --port=$PORT`
