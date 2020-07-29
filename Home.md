# HexQBot

### CoolQ Pro

在酷Q官网捐赠冲一波Pro：https://cqp.cc/，然后输入授权码就可以登录QQ了

### CQHTTP API

下载 cpk 文件，并复制到 “酷Q Pro\app” 目录下面。https://github.com/richardchien/coolq-http-api/releases

安装和使用 CQHTTP API 插件方法在这里：https://cqhttp.cc/docs/4.15/#/

### 配置 keys_conf.json

#### “baiducloud”

在百度智能云开启图像识别实例，保存 client_id 和 client_secret 到 “client_id” 和 “client_secret”。

运行 “app\Baidu_image\temp_data\get_token.py” 复制输出结果到 “access_token”。

#### "0xCTFadmin"

这个需要 0xCTF 平台的管理员账号密码，可以留空不加爬平台提交记录的功能。

#### "tianapi"

天行数据的 API https://www.tianapi.com/，注册登录，申请 “土味情话”，“网易云热评”，“彩虹屁”，“舔狗日记” 四个 API，然后在个人中心复制 APIKEY 到 "tianapi" 里面即可。

#### "self_qq"

用于登录酷Q的QQ账号。

### Python环境

Python 3.7.6 + bs4 + requests

### Run

开启酷Q，运行 main_bot.py 。