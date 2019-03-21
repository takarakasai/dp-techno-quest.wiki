```
curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 1659k  100 1659k    0     0   923k      0  0:00:01  0:00:01 --:--:--  922k
```

```
sudo -E -H python3 get-pip.pyCollecting pip
  Downloading https://files.pythonhosted.org/packages/d8/f3/413bab4ff08e1fc4828dfc59996d721917df8e8583ea85385d51125dceff/pip-19.0.3-py2.py3-none-any.whl (1.4MB)
    100% |████████████████████████████████| 1.4MB 3.7MB/s 
Collecting setuptools
  Downloading https://files.pythonhosted.org/packages/d1/6a/4b2fcefd2ea0868810e92d519dacac1ddc64a2e53ba9e3422c3b62b378a6/setuptools-40.8.0-py2.py3-none-any.whl (575kB)
    100% |████████████████████████████████| 583kB 3.3MB/s 
Collecting wheel
  Downloading https://files.pythonhosted.org/packages/96/ba/a4702cbb6a3a485239fbe9525443446203f00771af9ac000fa3ef2788201/wheel-0.33.1-py2.py3-none-any.whl
Installing collected packages: pip, setuptools, wheel
Successfully installed pip-19.0.3 setuptools-40.8.0 wheel-0.33.1
```

```
sudo -H -E pip3 install catkin_tools
Collecting catkin_tools
  Downloading https://files.pythonhosted.org/packages/f0/d5/9d10957855b7b693edadee37ceeeb85f6df3a2b807970e4d0034a3870cc1/catkin_tools-0.4.4.tar.gz (343kB)
    100% |████████████████████████████████| 348kB 3.3MB/s 
Collecting catkin-pkg>0.2.9 (from catkin_tools)
  Downloading https://files.pythonhosted.org/packages/90/b4/de50cae73a1863e61b64cf03576f5ee47c92b387e360a61fb93dd4ffd83c/catkin_pkg-0.4.10-py3-none-any.whl (73kB)
    100% |████████████████████████████████| 81kB 6.1MB/s 
Requirement already satisfied: setuptools in /usr/local/lib/python3.5/dist-packages (from catkin_tools) (40.8.0)
Collecting PyYAML (from catkin_tools)
  Downloading https://files.pythonhosted.org/packages/9f/2c/9417b5c774792634834e730932745bc09a7d36754ca00acf1ccd1ac2594d/PyYAML-5.1.tar.gz (274kB)
    100% |████████████████████████████████| 276kB 4.2MB/s 
Collecting osrf-pycommon>0.1.1 (from catkin_tools)
  Downloading https://files.pythonhosted.org/packages/4a/b7/3dcf791db66ec3288b8a5e5eb5bd8716fab62d176d02e6710aa4f7f319ed/osrf_pycommon-0.1.6-py3-none-any.whl
Collecting python-dateutil (from catkin-pkg>0.2.9->catkin_tools)
  Downloading https://files.pythonhosted.org/packages/41/17/c62faccbfbd163c7f57f3844689e3a78bae1f403648a6afb1d0866d87fbb/python_dateutil-2.8.0-py2.py3-none-any.whl (226kB)
    100% |████████████████████████████████| 235kB 3.4MB/s 
Requirement already satisfied: pyparsing in /usr/lib/python3/dist-packages (from catkin-pkg>0.2.9->catkin_tools) (2.0.3)
Collecting docutils (from catkin-pkg>0.2.9->catkin_tools)
  Downloading https://files.pythonhosted.org/packages/36/fa/08e9e6e0e3cbd1d362c3bbee8d01d0aedb2155c4ac112b19ef3cae8eed8d/docutils-0.14-py3-none-any.whl (543kB)
    100% |████████████████████████████████| 552kB 4.4MB/s 
Requirement already satisfied: six>=1.5 in /usr/lib/python3/dist-packages (from python-dateutil->catkin-pkg>0.2.9->catkin_tools) (1.10.0)
Building wheels for collected packages: catkin-tools, PyYAML
  Building wheel for catkin-tools (setup.py) ... done
  Stored in directory: /root/.cache/pip/wheels/6e/f3/2b/fa0ac469a3defb3976eff32fe78d16ca6eee7316b600479ee5
  Building wheel for PyYAML (setup.py) ... done
  Stored in directory: /root/.cache/pip/wheels/ad/56/bc/1522f864feb2a358ea6f1a92b4798d69ac783a28e80567a18b
Successfully built catkin-tools PyYAML
Installing collected packages: python-dateutil, docutils, catkin-pkg, PyYAML, osrf-pycommon, catkin-tools
Successfully installed PyYAML-5.1 catkin-pkg-0.4.10 catkin-tools-0.4.4 docutils-0.14 osrf-pycommon-0.1.6 python-dateutil-2.8.0
```

- ref : https://pip.pypa.io/en/stable/installing/
- ref : 