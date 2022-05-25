When testing the library on pytest, remember to add `--extra-index-url` to specify dependencies on test-pypi.
E.g., 
`pip install --index-url https://test.pypi.org/simple/ --extra-index-url https://pypi.org/simple scikit-mobility==1.3.0a2`