# ДЗ7. Квантизация и hard-label дистилляция

Отчёт, код, таблицы и выводы находятся в [homework_compression_student.ipynb](homework_compression_student.ipynb).
Бейзлайн и ученик — Qwen3-0.6B, учитель — Qwen3-32B. Меньшая модель того же семейства разрешена шаблоном. Все модели оцениваются на одинаковых 256 примерах MASSIVE ru-RU dev. Пакет оценки — 32 для маленькой модели, 8 для учителя. Seed — 42, greedy decoding (`use_model_defaults=False`), thinking выключен, максимум 128 новых токенов. Ревизии моделей и данных закреплены в ноутбуке.

Quality на 256 примерах dev: бейзлайн — **10.48%**, учитель — **57.81%**, лучший ученик — **53.76%**. Ученик сохраняет **93.00%** качества учителя, условие 90% выполнено. Лучший запуск: 3 эпохи, lr=5e-5, 504 ответа учителя.

## Воспроизведение

Нужна одна GPU с 80 ГБ памяти для учителя. Эксперименты выполнены на A100 80GB, GPU 0. Для полного повторения скопируйте ноутбук и Dockerfile в новую рабочую папку, чтобы не смешивать новые результаты с приложенными.

```bash
sudo docker build -t hw7-compression .
sudo docker run --rm -it --gpus device=0 --ipc=host \
  -e NVIDIA_REQUIRE_CUDA='cuda>=12.0' -e CUDA_VISIBLE_DEVICES=0 \
  -e TOKENIZERS_PARALLELISM=false -e HF_HOME=/cache \
  -e OMP_NUM_THREADS=4 -e MAX_JOBS=4 -e TORCHINDUCTOR_COMPILE_THREADS=4 \
  -v "$PWD":/homework -v hw7-hf-cache:/cache \
  hw7-compression bash
```

Внутри контейнера:

```bash
python - <<'PY'
from pathlib import Path
import nbformat
from nbclient import NotebookClient

path = Path("homework_compression_student.ipynb")
notebook = nbformat.read(path, as_version=4)
client = NotebookClient(notebook, timeout=None, kernel_name="python3")
try:
    client.execute()
finally:
    nbformat.write(notebook, path)
PY
```

Квантизация выполняется через llmcompressor: два AWQ-запуска для сравнения MASSIVE/WikiText, два GPTQ и один SmoothQuant. Каждое обучение ученика начинается с исходных предобученных весов и использует одинаковые ответы учителя: 1 эпоха / LR 2e-5, 3 эпохи / LR 2e-5, 3 эпохи / LR 5e-5.

## Результаты

В `artifacts_compression_hw/` находятся:

- `evaluations.json` — фиксированный dev, конфигурации, предсказания и все пять метрик для каждого запуска;
- `environment.json` — фактические версии библиотек;
- `quantized/` — пять сохранённых квантизированных моделей с токенизаторами;
- `teacher_answers/answers.jsonl` — ответы учителя на train;
- `student_sft/` — лучший обученный ученик с токенизатором.

При выборе ученика используется dev, отдельная итоговая test-выборка не оценивалась. Выводы относятся к этому небольшому эксперименту. При повторении в той же папке уже записанные результаты бейзлайна и квантизации используются повторно; для независимого полного запуска нужна новая папка.

Файлы весов превышают 100 MiB и отслеживаются через [Git LFS](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github). После клонирования репозитория установите Git LFS и загрузите веса:

```bash
git lfs install --local
git lfs pull
```
