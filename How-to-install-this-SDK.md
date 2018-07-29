You have several ways to install this SDK

## Install from pip repo
``pip install dellemc-unity-sdk`` or ``pip3 install dellemc-unity-sdk`` <br>
[link to pypi](https://pypi.org/project/dellemc-unity-sdk/)

## Install from source

### Variant 1

    git clone https://github.com/ansible-dellemc-unity/dellemc-unity-sdk.git
    cd dellemc-unity-sdk
    python setup.py sdist
    sudo pip install dist/dellemc_unity_sdk.xxxx.tar.gz

### Variant 2

    git clone https://github.com/ansible-dellemc-unity/dellemc-unity-sdk.git
    cd dellemc-unity-sdk
    python setup.py sdist bdist_wheel
    sudo pip install dist/dellemc_unity_sdk-XXXX-pyY-none-any.whl  

