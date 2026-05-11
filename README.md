# Multimodal Audio Description System for Images

Репозиторий содержит программную часть ВКР по теме разработки мультимодальной системы генерации аудиоописаний изображений. Проект объединяет captioning-модель, текстовую постобработку с учетом OCR и синтез речи для получения аудиоописания изображения.

## Что входит в репозиторий

```text
notebooks/
  01_data_preparation.ipynb
  02_vision_model_comparison.ipynb
  03_multimodal_finetuning.ipynb
  04_text_postprocessing_comparison.ipynb
  05_final_system_evaluation.ipynb
artifacts/
  figures/      # графики и качественные примеры
  results/      # CSV/JSON с метриками и предсказаниями
  audio/        # примеры синтезированных аудиоописаний
data/
  README.md     # описание ожидаемой структуры данных
checkpoints/
  README.md     # описание ожидаемой структуры весов модели
docs/
  github_appendix.md
```

Датасеты и обученные веса не включены в Git: локально они занимали около 47 ГБ и 494 МБ соответственно. В репозитории оставлены ноутбуки, итоговые таблицы, графики и аудиопримеры, достаточные для просмотра хода экспериментов и результатов.

## Порядок воспроизведения

Рекомендуется Python 3.10+ и GPU с CUDA для этапов обучения и инференса PaliGemma.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

После установки зависимостей подготовьте данные по инструкции в `data/README.md`, затем запускайте ноутбуки по порядку:

1. `01_data_preparation.ipynb` - подготовка и фильтрация COCO, VizWiz и TextCaps.
2. `02_vision_model_comparison.ipynb` - сравнение базовых vision-language моделей.
3. `03_multimodal_finetuning.ipynb` - дообучение PaliGemma.
4. `04_text_postprocessing_comparison.ipynb` - сравнение моделей текстовой постобработки.
5. `05_final_system_evaluation.ipynb` - итоговая оценка пайплайна и генерация аудио.

Если обученный чекпоинт отсутствует, его нужно получить запуском ноутбука `03_multimodal_finetuning.ipynb`. Ожидаемый путь описан в `checkpoints/README.md`.

## Основные результаты

Сравнение vision-language моделей на валидационной выборке:

| Model | BLEU | METEOR | CIDEr | Avg time, sec |
| --- | ---: | ---: | ---: | ---: |
| BLIP | 0.181 | 0.454 | 0.644 | 0.147 |
| PaliGemma | 0.271 | 0.399 | 0.743 | 0.669 |

Итоговая валидация дообученной модели:

| BLEU | METEOR | CIDEr | Avg time, sec | Samples |
| ---: | ---: | ---: | ---: | ---: |
| 0.312 | 0.492 | 1.026 | 0.298 | 600 |

Сравнение вариантов финального пайплайна:

| Variant | BLEU | METEOR | CIDEr | Avg time, sec |
| --- | ---: | ---: | ---: | ---: |
| Full pipeline | 0.183 | 0.422 | 0.623 | 2.993 |
| Without OCR | 0.273 | 0.490 | 0.793 | 0.444 |
| Without postprocessing | 0.306 | 0.512 | 1.005 | 0.373 |

Метрики отражают автоматическое сходство с эталонными описаниями. Полный пайплайн дополнительно оптимизировался под практическую задачу: учет текста на изображении, нормализация описания и генерация аудио.

## Данные

В экспериментах используются открытые наборы данных:

- COCO Captions 2017;
- VizWiz Captions;
- TextCaps.

Файлы данных не включены в репозиторий. Это сделано из-за объема и условий распространения датасетов. Подробная ожидаемая структура директорий приведена в `data/README.md`.

## Артефакты

Ключевые результаты лежат в `artifacts/results`, графики - в `artifacts/figures`, примеры аудиоописаний - в `artifacts/audio/05_final_system_evaluation`.

Полезные файлы для быстрого просмотра:

- `artifacts/results/02_vision_model_comparison/model_comparison_summary.csv`
- `artifacts/results/03_multimodal_finetuning/final_validation_metrics.json`
- `artifacts/results/04_text_postprocessing_comparison/text_model_comparison_summary.csv`
- `artifacts/results/05_final_system_evaluation/ablation_metrics.csv`
- `artifacts/figures/05_final_system_evaluation/qualitative_final_gallery.png`

## Примечание для ВКР

Методические рекомендации допускают размещение полного исходного кода в публично доступном репозитории вместо включения длинных листингов в приложение. Черновик текста приложения подготовлен в `docs/github_appendix.md`.
