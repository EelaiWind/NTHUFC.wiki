#### 安裝 facebook-sdk
    $ git clone https://github.com/EelaiWind/facebook-sdk.git
    $ cd facebook-sdk/
    $ sudo python2 setup.py install
    $ pip list #查看是否安裝成功
    ...
    facebook-sdk (1.0.0a0)
    ... 

#### 安裝 python_oauth
必須先安裝 python_oauth 才能安裝 python-flickr-api

    $ git clone https://github.com/EelaiWind/python_oauth.git
    $ cd python_oauth/
    $ sudo python2 setup.py install
    $ pip list #查看是否安裝成功
    ...
    oauth (1.0.1)
    ...

#### 安裝 python-flickr-api
必須先安裝 python_oauth 才能安裝 python-flickr-api

    $ git clone https://github.com/EelaiWind/python-flickr-api.git
    $ cd python-flickr-api/
    $ sudo python2 setup.py install
    $ pip list #查看是否安裝成功
    ...
    flickr-api (0.5)
    ...

#### 測試Flickr 跟 Fcebook API

建立一個 authorization_token.py 包含以下內容: ([Facebook access token 與 Flickr API KEY 取得教學](https://github.com/EelaiWind/NTHUFC/wiki/Facebook-access-token-%E8%88%87-Flickr-API-KEY-%E5%8F%96%E5%BE%97%E6%95%99%E5%AD%B8))

    __facebook_page_token = 'XXXXX' #facebook access token
    __flickr_api_key = 'XXXXX' #Flickr API KEY
    __flickr_api_secret = 'XXXXX' #Flickr API SECRET

執行 testAuthorization.py ([source](https://github.com/EelaiWind/NTHUFC/blob/master/testAuthorization.py)) 必須在跟**authorization_token.py 相同的目錄**中執行

    $ python2 testAuthorization.py
    Testing Flickr API ...
    https://www.flickr.com/services/oauth/authorize?....  #會出現一段網址，請用瀏覽器開啟

![授權頁面](https://c1.staticflickr.com/1/664/23500460849_f61d0897a6_o.jpg)  
按下授權之後會跳轉到另外一個XML頁面，請把 oauth_verifier 欄位的內容複製下來並貼回 termimal中  
![XML頁面](https://c1.staticflickr.com/1/751/23842295216_cd2a4067d6_o.jpg)  

    verifier code = XXXXX #把 oauth_verifier 欄位的內容貼上來
    **Person(id='138506275@N05', username='nthuphoto60')** #如果看到這一行就表示 Flickr 授權成功
    Testing Facebook API...
    **攝影競賽 (id = 1528712347441804)** #如果看到這一行就表示 Facebook 授權成功

testAuthorization.py 執行完成之後會產生一個 **oauth_verifier.txt**

#### 授權檔案放置位置
1. authorization_token.py 放到 `NTHUFC/photos/` 目錄下
2. oauth_verifier.txt 放到 `NTHUFC/` 目錄下

### API 使用教學
1. [Flickr API](https://github.com/alexis-mignon/python-flickr-api/wiki/Tutorial)
2. [Facebook API](https://github.com/EelaiWind/facebook-sdk/blob/master/docs/api.rst)