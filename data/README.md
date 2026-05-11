# Data Directory

Исходные датасеты не хранятся в репозитории. Для полного воспроизведения ноутбуков ожидается такая локальная структура:

```text
data/
  coco/
    annotations/
    train2017/
    val2017/
  wizwiz/
    annotations/
      train.json
      val.json
      test.json
    train/
    val/
  textcaps/
    dataset_dict.json
    train/
    val/
    test/
  processed/
    train.json
    val.json
    val_vizwiz.json
    test.json
    textcaps_images/
```

`data/processed` создается ноутбуком `notebooks/01_data_preparation.ipynb`.

Использованные источники данных:

- COCO Captions 2017;
- VizWiz Captions;
- TextCaps.

Данные исключены из Git из-за большого объема и условий распространения исходных наборов.
