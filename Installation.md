RoBOB is available on PyPI so it's straightforward to install it. We would recommend however to work in an isolated `virtualenv`:

```
virtualenv env
source env/bin/activate
pip install robob
```

You are now ready to start running your benchmarks like so:
```
robob <path to benchmark>
```

## Troubleshooting

### Installing virtualenv

Installation of virtualenv is again quite straightforward using pip:

```
$ [sudo] pip install virtualenv
```

For more details you can check this page : https://virtualenv.pypa.io/en/latest/installation.html

### Missing python libraries

Make sure that you have activated your virtualenv before running `robob.py`
```
source env/bin/activate
./robob.py <path to benchmark>
```