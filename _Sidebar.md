### kodi常见问题
* [设置中文](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/kodi%E8%AE%BE%E7%BD%AE%E4%B8%AD%E6%96%87)
* 安装插件
* 中文乱码解决方法
### 插件使用
* **bangumi插件**
* **cine插件**
* **bilibili插件**
  * 获取并设置sessdata
  * 获取并设置uid
* **jsososo插件**
  * 获取并设置网易云 MUSIC_U
  * 获取并设置QQ音乐cookies
### 插件开发
* **bangumi/cine插件**
  * [开发文档（通用）](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89)
    * [get_categories()函数中“注册”](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_categories函数中注册)
    * [创建所需函数](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#创建所需函数)
    * [get_xxx_categories() 函数](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_xxx_categories-函数)
    * [get_xxx_videos(url,page) 函数](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_xxx_videosurlpage-函数)
    * [get_xxx_source(url) 函数](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_xxx_sourceurl-函数)
    * [get_xxx_mp4(url) 函数](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_xxx_mp4url-函数)
  * [内置函数（通用）](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6---%E5%86%85%E7%BD%AE%E5%87%BD%E6%95%B0%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89)
    * [get_html()](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6---%E5%86%85%E7%BD%AE%E5%87%BD%E6%95%B0%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#get_html)
    * [post_html()](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6---%E5%86%85%E7%BD%AE%E5%87%BD%E6%95%B0%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#post_html)
    * [unix_to_data()](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6---%E5%86%85%E7%BD%AE%E5%87%BD%E6%95%B0%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89#unix_to_data)
* **cine插件**
  * [快速适配支持maccms采集的网站](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/cine%E6%8F%92%E4%BB%B6---%E5%BF%AB%E9%80%9F%E9%80%82%E9%85%8D%E6%94%AF%E6%8C%81maccms%E9%87%87%E9%9B%86%E7%9A%84%E7%BD%91%E7%AB%99)
    * [get_maccms_xxx(api,url,keyword,page,banid,debug)](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/cine%E6%8F%92%E4%BB%B6---%E5%BF%AB%E9%80%9F%E9%80%82%E9%85%8D%E6%94%AF%E6%8C%81maccms%E9%87%87%E9%9B%86%E7%9A%84%E7%BD%91%E7%AB%99#get_maccms_xxxapiurlkeywordpagebaniddebug)
    * [快速适配采集站示例](https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/cine%E6%8F%92%E4%BB%B6---%E5%BF%AB%E9%80%9F%E9%80%82%E9%85%8D%E6%94%AF%E6%8C%81maccms%E9%87%87%E9%9B%86%E7%9A%84%E7%BD%91%E7%AB%99#快速适配采集站示例)
* **vid插件**
* **reallive插件**



[开发文档（通用）]:https://github.com/zhengfan2014/xbmc-kodi-private-china-addons/wiki/bangumi-cine%E6%8F%92%E4%BB%B6%E5%BC%80%E5%8F%91%E6%96%87%E6%A1%A3%EF%BC%88%E9%80%9A%E7%94%A8%EF%BC%89