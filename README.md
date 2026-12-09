# Froala WYSIWYG Editor Python SDK

Easing the [Froala WYSIWYG HTML Editor](https://github.com/froala/wysiwyg-editor) server side integration in Python projects.

## Supported versions

| | Supported |
| --- | --- |
| Python | 3.10 and later (tested on 3.15). Python 2 is no longer supported. |
| [Wand](https://docs.wand-py.org/) | 0.7.3 and later, with the [ImageMagick](https://imagemagick.org/) library installed |

The minimum Python version is declared in `pyproject.toml` (`requires-python`), so pip refuses to install the SDK on an older interpreter.

The examples were checked on Python 3.15 with Django 6.1, Flask 3.1 and Pyramid 2.1.

## Dependencies

[Wand ImageMagick binding for Python](https://docs.wand-py.org/). Wand needs the ImageMagick library itself, for example `brew install imagemagick` on macOS or `apt-get install libmagickwand-dev` on Debian and Ubuntu.

## Installation

1. Clone this repo or download the zip.

2. Install the SDK and its dependencies with `pip install .` from the repo root, or load the `froala_editor` directory in your project and import it.

3. To run Django examples (`pip install django`):

 * Go to `django_examples` directory.
 * `$ python manage.py runserver` to start a server at `http://localhost:8000/`.

4. To run Flask examples (`pip install flask`):

 * Go to `flask_examples` directory.
 * `$ python server.py` to start a server at `http://localhost:5000/`.
 * Start it with `python server.py` rather than `flask run`: the SDK saves uploads relative to the script that started the server.

5. To run Pyramid examples (`pip install pyramid`):

 * Go to `pyramid_examples` directory.
 * `$ python server.py` to start a server at `http://localhost:7000/`.

## Import lib

```python
from froala_editor import File, Image, S3

from froala_editor import DjangoAdapter, FlaskAdapter, PyramidAdapter
# Or make a custom adapter for your framework.
```

## Releasing

How to build the package and publish it to PyPI is in [RELEASING.md](https://github.com/froala/wysiwyg-editor-python-sdk/blob/master/RELEASING.md).

## Documentation

 * [Official documentation](https://www.froala.com/wysiwyg-editor/docs/sdks/python)

## Help
- Found a bug or have some suggestions? Just submit an issue.
- Having trouble with your integration? [Contact Froala Support team](http://froala.dev/wysiwyg-editor/contact).


## License

The Froala WYSIWYG Editor Python SDK is licensed under MIT license. However, in order to use Froala WYSIWYG HTML Editor plugin you should purchase a license for it.

Froala Editor has [3 different licenses](http://froala.com/wysiwyg-editor/pricing) for commercial use.
For details please see [License Agreement](http://froala.com/wysiwyg-editor/terms).