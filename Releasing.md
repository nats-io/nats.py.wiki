
- Get a =pypi= account

- Configure =~/.pypirc= with your creds

#+BEGIN_SRC 
[distutils]
index-servers =
    pypi

[pypi]
username:user
password:password
#+END_SRC

- Checkout a tagged release then do the upload using `twine`

#+BEGIN_SRC 
python setup.py sdist
twine upload dist/asyncio-nats-client-X.Y.Z.tar.gz
#+END_SRC
