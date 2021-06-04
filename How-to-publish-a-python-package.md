Go to here for the full reference: https://www.freecodecamp.org/news/build-your-first-python-package/


In the base-LASED folder run `python setup.py sdist bdist_wheel` and then go to the dist folder and run `twine upload dist/*`. You should be prompted by your username and password.