# Heron-API, 量化交易接口的Python封装

对主流支持Linux的量化交易接口进行封装，并保持与官方API的一致，可结合Heron构建量化交易系统，也可直接使用Heron-API

## 安装

### PIP
    
    pip install heron_api

### 源码安装

    git clone git@github.com:MeiQuant/heron-api.git
    cd heron-api
    python setup.py install

## 使用

    from heron_api.ctp.option import MdApi, TdApi
