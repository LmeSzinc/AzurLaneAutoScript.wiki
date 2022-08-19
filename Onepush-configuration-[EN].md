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

<details>
<summary>Mail</summary>

Mail is sent via SMTP。You need to obtain the following parameters from your mail service provider (such as Gmail)
```python
    _params = {
        "required": ["host", "user", "password"],
```
* `host`: smtp server address.
* `user`: username, usually this is your mailbox address.
* `password`: password to login, for some service provider you need to apply for an individual key to use smtp.
* `port`: smtp server port, use ssl port(465, 587, etc.) for secure if possible.
* `ssl`: explicitly specifies to use ssl connection. When the port is 465, ssl will be used automatically.

Commom mail service：
* gmail: https://support.google.com/mail/answer/7104828
  - host: `smtp.gmail.com`
  - port: `587`
  - **ssl**: `true`


</details>

***

For other platform, please refer to their document for more details.  
Feel free to add more tutorials ![](https://img.shields.io/badge/help-wanted-blueviolet) 

## Configuration
Configuration is in json format. Need two items: push service name `provider` and the corresponding parameter dictionary `params`.

In the case of Bark, the parameters `key` have been obtained above: `Vg*******************`
So the final configuration is
```json
{
    "provider": "bark",
    "params": {
        "key": "Vg*******************"
    }
}
```
Let's add more parameter, such as `sound`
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
<summary>More Examples</summary>

* Mail  
*don't forget ssl*
```json
{
    "provider": "smtp",
    "params": {
        "host": "smtp.gmail.com",
        "port": 587,
        "ssl": true,
        "user": "your@gmail.com",
        "password": "abcdefghijklmnopq"
    }
}
```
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

* discord
```json
{
    "provider": "discord", 
    "params": {
        "webhook": "https://discord.com/api/webhooks/12345678912345678900/verylongstring_veryveryverylongstring"
    }
}
```

</details>

In case you mess up, you can verify you json format [here](https://jsonlint.com/)

Finally, copy your json to Alas -> Debug Settings -> Error notify config.