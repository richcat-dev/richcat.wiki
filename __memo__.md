testpypiへのアップロードはバージョンを指定する必要がある
```
twine upload --repository testpypi dist/richcat-<VERSION>-py3-none-any.whl
```

testpypiからのインストール
```
pip install <DEPENDENCE_LIBRARIES>
pip --no-cache-dir install --upgrade --index-url https://test.pypi.org/simple/ richcat==<VERSION>
```