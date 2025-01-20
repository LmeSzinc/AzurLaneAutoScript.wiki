# Error notify configuration
Alas use [Onepush](https://github.com/y1ndan/onepush) for push message. Support multiple platforms like Bark, ServerChan, Discord, mail(SMTP) etc.

Complete support list here [Onepush providers](https://github.com/y1ndan/onepush/tree/main/onepush/providers)

## Obtain params
Each platform requires different parameters.

***

Take [Bark](https://apps.apple.com/us/app/bark-customed-notifications/id1403753865) as example,

In Onepush repository，find `_params` in [providers/bark.py](https://github.com/y1ndan/onepush/blob/main/onepush/providers/bark.py) 
```python
    _params = {
        'required': ['key'],
```
This shows that this provider requires `key` as parameters.

In Bark APP, we can find `key` here in the server list
<details>
<summary>Show Picture</summary>

![image](https://user-images.githubusercontent.com/22175295/185565400-e7d99352-be45-403b-9d10-463da6863c31.png)
</details>

In this example `key` is `Vg*******************`

***

For other platform, please refer to their document for more details.  
Feel free to add more tutorials ![](https://img.shields.io/badge/help-wanted-blueviolet) 

## Configuration
Configuration is in yaml format. Need push service name `provider` and their corresponding parameters.

### Bark
In the case of Bark, the parameters `key` have been obtained above: `Vg*******************`
So the final configuration is
```yaml
provider: bark
key: Vg*******************
```

Let's add more parameter, such as `sound`
```yaml
provider: bark
key: Vg*******************
sound: alert
```

### Mail  
*don't forget ssl*

```yaml
provider: smtp
host: smtp.gmail.com   # smtp server address
user: your@gmail.com   # username, usually this is your mailbox address
password: Passw0rd!    # password to login, for some service provider you need to apply for an individual key to use smtp.
port: 587              # smtp server port, use ssl port(465, 587, etc.) for secure if possible.
ssl: true              # explicitly specifies to use ssl connection. When the port is 465, ssl will be used automatically.
```

```yaml
provider: smtp
host: smtp.qq.com
user: 123456789@qq.com
password: Passw0rd!
port: 465
# ssl: true
```

<details>
<summary>Commom mail service</summary>

* gmail: https://support.google.com/mail/answer/7104828
  - host: `smtp.gmail.com`
  - port: `587`
  - **ssl**: `true`

</details>

### Discord Webhook

> [Document](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)

```yaml
provider: discord 
webhook: https://discord.com/api/webhooks/12345678912345678900/verylongstring_veryveryverylongrandomstring
```

### Pushplus

> [Official website](https://www.pushplus.plus/)

```yaml
provider: pushplus
token: ********************
```

### Pushdeer

> [Official website](https://www.pushdeer.com/product.html)

```yaml
provider: pushdeer
pushkey: **********************
```

### ServerChanTurbo

> [Official website](https://sct.ftqq.com/)

```yaml
provider: serverchanturbo 
sctkey: SCT16*************************
```
### Telegram Bot

> [Document](https://core.telegram.org/bots/api#sendmessage)

```yaml
provider: telegram
token: 16xxxxxxx:xxxxxxxxxxx       # get from @BotFather
userid: 10000000                   # get from @userinfobot
api_url: api.telegram.org
```

### Wechatwork application

> [Document](https://work.weixin.qq.com/api/doc/90000/90135/90236)

```yaml
provider: wechatworkapp
corpid: xxxxxxxx
corpsecret: xxxxxxxx
agentid: 10001
```

### Wechatwork bot

> [Document](https://work.weixin.qq.com/api/doc/90000/90136/91770)

```yaml
provider: wechatworkbot
key: xxxxxxxx
```

### dingtalk

> [Document](https://open.dingtalk.com/document/robots/custom-robot-access)

```yaml
provider: dingtalk
token: xxxxxxxx
```

### go-cqhttp

> [Document](https://docs.go-cqhttp.org/api/#%E5%8F%91%E9%80%81%E6%B6%88%E6%81%AF)

```yaml
provider: gocqhttp
endpoint: http://cqhttp.example.com:5700
access_token: YOUR_TOKEN
message_type: private
# user_id: 12345678
# group_id: 12345678
```

### gotify

> [Document](https://gotify.net/docs/pushmsg)

```yaml
provider: gotify
url: http://gotify.example.com
token: YOUR_TOKEN       # Applications Token
```

### Custom webhook
```yaml
provider: custom
url: https://your.web.hook/path   # your webhook
method: post                      # http method
data:                             # data dict
  your_arg: aaa
  your_arg2: bbb
```

Finally, copy your yaml to Alas -> Debug Settings -> Error notify config.

## Test pushing
![Mails](https://user-images.githubusercontent.com/22175295/188935380-efb5cd48-3a10-489e-8723-1e80a8b87226.png)

Open mail page in game, find any task and clear its `next run` to add it to the waiting queue, then run alas. This will send a GamePageUnknownError few seconds later.