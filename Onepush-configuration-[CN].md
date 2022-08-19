# 错误推送设置
Alas 使用 [Onepush](https://github.com/y1ndan/onepush) 提供消息推送。可接入各种消息平台，例如 Bark, ServerChan, Discord, 邮件等。
支持列表见 [Onepush providers](https://github.com/y1ndan/onepush/tree/main/onepush/providers)

## 获取推送参数
每个平台所需要的参数不同。

***

以 [Bark](https://apps.apple.com/us/app/bark-customed-notifications/id1403753865) 为例

在 Onepush 仓库中，查看 [providers/bark.py](https://github.com/y1ndan/onepush/blob/main/onepush/providers/bark.py) 
```python
    _params = {
        'required': ['key'],
```
表示该推送方法需要填写参数 `key`。

使用默认服务器时，在服务器列表中可以找到 `key` (红框标示处)
<details>
<summary>展开图片</summary>

![image](https://user-images.githubusercontent.com/22175295/185565400-e7d99352-be45-403b-9d10-463da6863c31.png)
</details>

即 `Vg*******************`

如果你有自己的 bark 服务器，需要将完整链接作为 `key`  

即 `https://bark.xxx.xxx/Fkq5***************`  

***

<details>
<summary>邮件</summary>

邮件通过SMTP服务发送。需要你在邮件服务商处获取以下参数
```python
    _params = {
        "required": ["host", "user", "password"],
```
* `host`: smtp 服务器地址
* `user`: 用户名，通常是你的邮箱。
* `password`: 登陆密码，一般为需要单独申请的授权码。
* `port`: smtp 服务器端口，如果有提供ssl端口(465)建议使用。
* `ssl`: 显式指定使用ssl连接，端口是465时会自动使用ssl。

常见邮箱：
* 163邮箱: https://note.youdao.com/ynoteshare/index.html?id=f9fef46114fb922b45460f4f55d96853
  - host: `smtp.163.com`
  - port: `465`
* qq邮箱: https://service.mail.qq.com/cgi-bin/help?subtype=1&&no=166&&id=28
  - host: `smtp.qq.com`
  - port: `465`
* gmail: https://support.google.com/mail/answer/7104828?hl=zh-Hans
  - host: `smtp.gmail.com`
  - port: `587`
  - ssl: `true`


</details>

***

其他平台请参考它们的文档获取需要的参数。  
没写到的欢迎补充 ![](https://img.shields.io/badge/help-wanted-blueviolet) 

## 推送配置
配置为 json 格式，顶层为字典，需要提供 推送服务名 `provider` 和对应的 参数字典 `params`。

以 Bark 为例，上面已经获取到了参数 `key`: `Vg*******************`
此时配置为
```json
{
    "provider": "bark",
    "params": {
        "key": "Vg*******************"
    }
}
```
更多参数，例如添加 `sound`
```diff
{
    "provider": "bark",
    "params": {
        "key": "Vg*******************",
+        "sound": "alarm"
    }
}
```

<details>
<summary>更多示例</summary>

* 邮件
```json
{
    "provider": "smtp",
    "params": {
        "host": "smtp.qq.com",
        "port": 465,
        "user": "123456789@qq.com",
        "password": "abcdefghijklmnopq"
    }
}
```
```diff
{
    "provider": "smtp",
    "params": {
        "host": "smtp.gmail.com",
        "port": 587,
+        "ssl": true,
        "user": "your@gmail.com",
        "password": "abcdefghijklmnopq"
    }
}
```

* server酱
```json
{
    "provider": "serverchan", 
    "params": {
        "sckey": "SCT16*************************"
    }
}
```

* discord
```json
{
    "provider": "discord", 
    "params": {
        "webhook": "https://discord.com/api/webhooks/12345678912345678900/verylongstring_veryveryverylongrandomstring"
    }
}
```

</details>


最后将得到的 json 填入 Alas 设置 -> 调试设置 -> 错误推送设置 即可