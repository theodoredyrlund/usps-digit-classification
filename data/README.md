# USPS handwritten digits

Use the [dataset directory for The Elements of Statistical Learning](https://hastie.su.domains/ElemStatLearn/datasets/) maintained by Trevor Hastie at Stanford. Download [zip.train.gz](https://hastie.su.domains/ElemStatLearn/datasets/zip.train.gz) and [zip.test.gz](https://hastie.su.domains/ElemStatLearn/datasets/zip.test.gz) into this directory. Keep both files compressed.

From the repository root on macOS or Linux, the equivalent commands are

```bash
base=https://hastie.su.domains/ElemStatLearn/datasets
curl -fL "$base/zip.train.gz" -o data/zip.train.gz
curl -fL "$base/zip.test.gz" -o data/zip.test.gz
gzip -t data/zip.train.gz data/zip.test.gz
```

The notebook checks for 7,291 training rows and 2,007 test rows. Each row has a digit followed by 256 grayscale values. Filtering for 3 and 8 leaves 1,200 training and 332 test images. Keep the original partition.

The raw files are excluded from Git. Check the source terms before redistributing any data. The saved notebook and report include illustrative digit samples.
