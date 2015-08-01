* `dat export` needs `-d` flag now, and doesn't give keys.
   ```sh
   dat export --help
   ```
   > dat export --dataset=<dataset-name> [--limit=<num>] [--format=json,csv]

   > Stream a range of rows out of a dataset. Dataset name required.


* `dat delete` is not documented here

   ```sh
   dat delete --help
   ```
   > dat delete <key> -d <dataset-name> -m <message>

   > Delete the given key in the dataset.

* `dat replicate` is not in the `dat` command list but `dat replicate --help` still works...?