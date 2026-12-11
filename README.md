# An Introduction to OME-Zarr for Big Bioimaging Data

This is a digital textbook that tries to explain the theory and practice behind using the [OME-Zarr data format](https://ngff.openmicroscopy.org/specifications/index.html) for big bioimaging data.
[Click here to access the book](https://ome-zarr-book.readthedocs.io/).

Feedback is very welcome, by [opening an issue](https://github.com/ome-zarr-py/ome-zarr-book/issues/new) on our GitHub issue tracker.

## Contributing

### Development

This book is built using [Jupyter Book](https://next.jupyterbook.org/).
To develop the book, it's recommended to use [uv](https://docs.astral.sh/uv/).

- Run `uv run jupyter lab` to start Jupyter
- Navigate to the `book` directory
- Right-click on one of the chapter's `.md` files and select "Open With" > "Jupytext Notebook"

All cells can be edited / run directly in this interface.

To build the book locally run:

```bash
cd book
uv run --group build jupyter book start --execute
```

This command will print a link that can be opened in a web browser to preview the book locally.

If you change the dependencies, make sure the `uv.lock` and `requirements.txt` files are up to date:
```bash
uv lock
uv export --format requirements.txt --no-hashes --no-annotate --no-dev --locked --no-header --output-file requirements.txt
```

### Making a book release

We are using calendar-based versioning. The version format is YYYY.V where YYYY is the year and V is a version number starting at 0 with the first release of the year and incremented by 1 each subsequent release. The version number resets to 0 at the beginning of the calendar year (i.e., January 1).

To make a release:
1. Push a tag with the correct format (see format definition above).
2. Make a release note on the [Github repo Releases](https://github.com/ome-zarr-py/ome-zarr-book/releases). Add a direct link to the released version of the docs using the form: https://ome-zarr-book.readthedocs/en/YYYY.V/
3. Verify that the build has completed on the [Read the Docs dashboard](https://app.readthedocs.org/projects/ome-zarr-book/).
4. Once the build has completed, verify that the new version is visible as the "Stable" version on [the book website](https://ome-zarr-book.readthedocs.io/en/stable/). Next verify that the new version is visible in the version switcher (bottom right-hand corner). The switcher is not visible on the home page, so visit one of the chapters to see it (e.g., ["Zarr and OME-Zarr"](https://ome-zarr-book.readthedocs.io/en/stable/storage/))

### Updating the zenodo data

To ensure old versions of the book continue to work, we version our [zenodo repository](https://doi.org/10.5281/zenodo.23943324) and reference specific versions of the data in the book examples. To update the data, do the following:

1. Log into Zenodo and go to [our Zenodo repository](https://doi.org/10.5281/zenodo.23943324).
2. Edit the entry as needed. Create a new version and release.
3. The new version has a new DOI and new link. Update the links where relevant in the book.
4. To avoid collisions between the new and old data, we set up pooch to extract the downloaded data into a version-specific folder. At every usage of pooch, update the `extract_dir` value to `ome-zarr-book-v<zenodo version>`. For example, if the version of the zenodo repository you want to target is v4, you would use `ome-zarr-book-v4`. For example, see [the parallel processing chapter](https://github.com/ome-zarr-py/ome-zarr-book/blob/c0f7175ae7be0e3ccafd04275b9b123daa8002e8/book/3-processing.md?plain=1#L42).

## Funding

The creation of this project was funded by the [OSCARS project](https://oscars-project.eu/), which received funding from the European Commission’s Horizon Europe Research and Innovation programme under grant agreement No. 101129751.

![OSCARS and EU logos](book/images/OSCARS-logo-EUflag.png)
