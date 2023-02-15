# FAQ よくある質問

## なぜAlasは稼働しない

```
INFO | No task pending
INFO | Wait until 2021-10-27 21:10:54 for task `Commission`
```

これはAlasはもう現時点で全てのプロセスを仕上げたからです。次のプロセス実行前には新しい操作しません。

```
CRITICAL | No task waiting or pending
CRITICAL | Please enable at least one task
```


logの言う通り、せめて一つのプロセスをオープンしてからプラグインをスタートしてください。



## なぜずっと機嫌回復（emotion recover）を実行しているのか

```
INFO | Click ( 507, 457) @ C3
INFO | Combat preparation.
INFO | [Emotion recovered] 2020-06-26 23:42:00
INFO | [Emotion recovered] 2020-06-26 23:42:00
INFO | [Emotion recovered] 2020-06-26 23:42:00
```

これはAlasが艦船の機嫌回復を待っているからです。（機嫌が悪いと好感度は下がる）

もしお望みの動き方ではなかったら、機嫌設定（Mood control）をチェックしてください。もし機嫌を無視する出撃させたいなら、「機嫌計算」（enable_emotion_reduce）をオフして、それから「機嫌を無視して出撃」（ignore_low_emotion_warn）をオンにする。

## どうやって収穫と海域出撃を同時に実行するのか

You don't need to do anything, This is automatic.

When you running "Main", "Event", "Raid", Alas will check reward from time to time according to your settings.

何もすることはありません。プラグインは自動的に処理できるのです。

複数の機能をオンにした場合、Alasはお設定のコンフィグによって、自動的に実行隊列を作ります。



## 現在画面で起動できません

```
INFO | <<< UI ENSURE >>>
INFO | Unknown ui page
INFO | Unable to goto page_main
WARNING | Starting from current page is not supported
WARNING | Supported page: ['page_main', 'page_campaign', 'page_fleet', 'page_exercise', 'page_daily', 'page_event', 'page_sp', 'page_mission', 'page_raid']
WARNING | Supported page: Any page with a "HOME" button on the upper-right
```

Alasをスタートする時のゲーム画面をチェックしてください。

Laoding画面ならスタートできない。



## なぜ新しいエミュレータを起動したらAlasはリンクダウンになるのか

## adb server version (36) doesn't match this client (41); killing...

それは今あなたのパソコンで二つバージョンのADBが稼働されていますから。

違うバージョンのADBツールはお互いに影響を与えます。一部のエミュレータは独自のADBツールを使用しているため、それらのプログラムが起動する際にバグを防ぐため他のADBサービスをシャットダウンにすることもあります。このような状況でAlasのADBサービスも共にシャットダウンになるのです。
解決するには：

- エミュレータの内蔵ADBツールをAlasのADBツールに切り替える

  もしお使いのAlasはreleasesページでダウンロードしたものなら、エミュレータのADBツールを`<Alasインストールディレクトリ>\toolkit\Lib\site-packages\adbutils\binaries`中のADBツールに切り替えてください。
  もし他の方法でAlasをインストールしたら、自分のパソコンの環境変数でのADBツールを探し出して、それを自分のADBツールに切り替えてください。
