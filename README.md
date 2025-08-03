# EasyOCR Train

- This repository is fork from [EasyOCR/trainer](https://github.com/JaidedAI/EasyOCR/tree/master/trainer) with targeted modifications to the codebase for easier to training.
  - Fixed
    - AttributeError: '_MultiProcessingDataLoaderIter' object has no attribute 'next'
      - `data_loader_iter.next()` to `next(data_loader_iter)`
    - ImportError: cannot import name 'validation' from 'test'
      - `test.py` to `validate.py`
  - Improved
    - Add map_location when `saved_model != ''`
      - `torch.load(opt.saved_model, map_location=device)`
    - Convert `words` to string in dataset
      - `self.df['words'] = self.df['words'].astype(str)`

- Added training data into `all_data/en_train_filtered` and create a `labels.csv` too.
  - The `labels.csv` should have `filename` and `words` columns.
  - The folder should be like this.

    ```text
    .
    ├── image_001.png
    ├── image_002.png
    ├── image_003.png
    ├── image_004.png
    └── labels.csv
    ```

- Added validation data into `all_data/en_val` and create a `labels.csv` too.

- Run `uv sync` and you can play the `trainer.ipynb`
