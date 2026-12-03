# Contributing to this project

## Pre-requisites

Requirements for development:

- [mil-kit](https://pypi.org/project/mil-kit/)
- [python 3.10+](https://www.python.org/downloads/)

To install mil-kit, run the following command:

```bash
pip install mil-kit
```

If you are using [uv](https://astral.sh/uv/) for Python version management, you can create a virtual environment and install the dependencies as follows:

```bash
uv tool install mil-kit
```

## Release process

### Generate the watermarked images (one command)

The ASM MIL committee shares new images as zip downloads of PSD files (e.g. `OneDrive_1_12-2-2026.zip`). The `process` command turns them into the 540px watermarked WebP images used in this repository. It:

1. Checks that every zip is intact. If any download is incomplete or corrupt, it stops before processing anything and lists the files to re-download.
2. Extracts the PSD files.
3. Removes all non-image layers and resizes to 540px.
4. Adds the watermark using the MIL metadata file.

Put the zip files in one folder, then run:

```bash
uvx mil-kit process -i path/to/zip/folder -m path/to/mil/excel/metadata.xlsx -f webp --max-resolution 540 -o watermark-540px
```

Or if you are using pip:

```bash
mil-kit process -i path/to/zip/folder -m path/to/mil/excel/metadata.xlsx -f webp --max-resolution 540 -o watermark-540px
```

> **Important**: Make sure to set `--max-resolution 540` and `-f webp` so the images match the size and format used by the ASM MDD website.

Check the summary at the end. Images that failed are copied to `watermark-540px/failed_files/`, and images with no match in the metadata are copied to `watermark-540px/no_metadata/`. Neither folder should be copied to this repository.

> **Note**: `process` requires mil-kit 0.11.0 or later. With older versions, use the step-by-step commands below.

### Alternative: step by step

If the PSD files are already extracted, you can run each step on its own.

Convert the PSD files to webp format. This also removes all the non-image layers:

```bash
uvx mil-kit export -d path/to/psd/files -r --max-resolution 540 -f webp -o path/to/webp/output
```

Then generate the watermarked images:

```bash
uvx mil-kit watermark -d path/to/webp/output -r -o watermark-540px -f webp -m path/to/mil/excel/metadata
```

If you are using pip, drop `uvx` from the commands above.

### Copy the watermarked images to this repository

Run the following command to copy the watermarked images to this repository:

```bash
cp watermark-540px/*.webp images-540px-webp/
```

### Update the metadata

After copying the watermarked images to this repository, you will need to update the metadata for the images. The metadata is stored in the `metadata` directory in this repository. You only need to copy the metadata provided by the ASM MIL committee to the `metadata` directory in this repository. Remove the old metadata files before copying the new ones to avoid confusion.

```bash
rm -rf metadata/*
cp -r path/to/mil/excel/metadata.xlsx metadata/
```

### Commit and push the changes to this repository

After updating the images and metadata, commit and push the changes to this repository:

```bash
git add .
git commit -m "Update images and metadata for the ASM MIL web catalog"
git push origin main
```

### Add tags and release on GitHub

The release process is automated using GitHub Actions. To trigger the release process, you need to add a tag to the latest commit and push it to GitHub. The tag should follow the format v{year}-{month}-{day} (e.g., v2024-06-01).

For example, to add a tag and push it to GitHub, run the following commands:

```bash
git tag v2024-06-01
git push origin --tag
```
