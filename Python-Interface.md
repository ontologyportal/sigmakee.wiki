Make sure you have python3

```sh
python --version
```

make sure you have pip or install with

```sh
sudo apt install python3-pip
```

install the py4j module

```sh
pip3 install py4j
```

Compile SigmaKEE then run with

```sh
java -Xmx10g -Xss1m -cp $SIGMA_CP com.articulate.sigma.KBmanager -p
```

then start python

```sh
user@user-machine:~/workspace/sigmakee$ python3
Python 3.8.2 (default, Jul 16 2020, 14:00:26)
[GCC 9.3.0] on linux

Type "help", "copyright", "credits" or "license" for more information.
>>> from py4j.java_gateway import JavaGateway
>>> gateway = JavaGateway()
>>> sigma_app = gateway.entry_point
>>> print(sigma_app.getTerms())

set([u'-1', u'-3', u'-6', u'-7235', u'.5', u'<=>', u'=>', u'AAA-Rating', u'AAM', u'AAV', u'ABPFn', u'ABTest', u'ACPowerSource', ...
```

Look at com.articulate.sigma.KBmanager.pythonServer() to expose the API of more classes
than just com.articulate.sigma.KB