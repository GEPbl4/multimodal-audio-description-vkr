# Checkpoints Directory

Обученные веса модели не хранятся в репозитории. Для запуска ноутбуков `04_text_postprocessing_comparison.ipynb` и `05_final_system_evaluation.ipynb` ожидается чекпоинт:

```text
checkpoints/
  03_multimodal_finetuning/
    stage_3_full/
      epoch_1/
        adapter_config.json
        adapter_model.safetensors
        tokenizer.json
        tokenizer.model
        tokenizer_config.json
        special_tokens_map.json
        preprocessor_config.json
        metadata.json
```

Чекпоинт можно восстановить запуском `notebooks/03_multimodal_finetuning.ipynb`.

Веса исключены из Git, потому что они занимают сотни мегабайт и лучше распространяются через отдельное облачное хранилище, Git LFS или Hugging Face Hub.
