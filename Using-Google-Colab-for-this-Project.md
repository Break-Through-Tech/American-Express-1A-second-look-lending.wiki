You can put this code at the top of your ipynb file:

```python
%pip -q install -U gdown

import gdown
import zipfile
from pathlib import Path

# Google Drive file ID
file_id = "16Hw2ydpruld8WQZqcwXQVfw0libbfdNd"

# Download the ZIP file to Colab's temporary storage
zip_path = "/content/synth_home_credit.zip"

# Match the relative paths used by the existing notebook
extract_dir = Path("../data")
extract_dir.mkdir(parents=True, exist_ok=True)

# Download the ZIP file
gdown.download(id=file_id, output=zip_path, quiet=False)

# Extract files into the expected data directory
with zipfile.ZipFile(zip_path, "r") as zip_ref:
    zip_ref.extractall(extract_dir)

# Verify that the existing CSV path works
expected_file = Path("../data/csv_files/train/train_base.csv")
print("Extraction directory:", extract_dir.resolve())
print("Training file exists:", expected_file.exists())
```