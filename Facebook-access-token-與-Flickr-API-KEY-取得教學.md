#### Flickr API_KEY 與 API_SECRET
前往 [攝影競賽APP](https://www.flickr.com/services/apps/72157662134724386/key/) 頁面，並登入(帳號密碼與server的相同)  
![Flickr API key & secret 頁面](https://c2.staticflickr.com/6/5758/23786737071_69b0678940_o.jpg)  
並且分別把 key 跟 secret 存到 [authorization_token.py](https://github.com/EelaiWind/NTHUFC/wiki/%E5%AE%89%E8%A3%9Dfacebook%E8%88%87flickr%E7%9A%84library#%E6%B8%AC%E8%A9%A6flickr-%E8%B7%9F-fcebook-api) 當中



#### Facebook page token
前往 Facebook 的 [Graph API Explorer](https://developers.facebook.com/tools/explorer/145634995501895/) 頁面並登入(用自己的臉書帳號)  

1. Application 選 NTHUFC，然後按Get Page Access Token  
![步驟一](https://c2.staticflickr.com/6/5651/23501467159_9725d67def_o.jpg)  
  
2. 按確定  
![步驟二](https://c1.staticflickr.com/1/728/23241206904_9389e04606.jpg)

3. Get Token 的地方選擇 **攝影競賽** 粉絲專頁  
![步驟三](https://c2.staticflickr.com/6/5804/23241206774_dbb9036f5b_o.jpg)  

4. 點選 acces token 左邊的藍色圓圈圖示，確認scope 是否包含 `manage_pages, publish_actions, public_profile` 三項，之後再點選下方的 Open in Access Token Tool  
![步驟四](https://c2.staticflickr.com/6/5774/23869544245_76f0bcd242_z.jpg)

5. 按下方的 Extend Access Token 按鈕延長token的使用期限，本來只有幾個小時，延長過可以用幾個月  
![步驟五](https://c2.staticflickr.com/6/5777/23761019972_11f681a1a6_z.jpg)

6. 把新的 access token 貼到 [authorization_token.py](https://github.com/EelaiWind/NTHUFC/wiki/%E5%AE%89%E8%A3%9Dfacebook%E8%88%87flickr%E7%9A%84library#%E6%B8%AC%E8%A9%A6flickr-%E8%B7%9F-fcebook-api) 當中  
![步驟六](https://c2.staticflickr.com/6/5711/23786880071_3b5085b399_c.jpg)