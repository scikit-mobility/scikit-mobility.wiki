When testing the library on pytest, remember to add `--extra-index-url` to specify dependencies on test-pypi.
E.g., 
`python3 -m pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/pypi scikit-mobility==1.3.0.a5 --no-cache-dir`