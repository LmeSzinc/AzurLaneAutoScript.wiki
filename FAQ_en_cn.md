# FAQ 常见问题

这里列举了一些常见问题.

Here list some frequently asked questions (FAQ).

## 舰队心情不足导致无法继续出击 | Not enough fleet emotions to continue the attack ([#1849](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/1849))

以下情况会导致心情计算错误：

  - 手动玩过游戏，Alas 无法追踪.
  - 出击沉船扣 10 心情.
  - Alas 内设置与游戏内不符, 例如设置了后宅二楼但是有一艘忘记放进二楼.
  - 多个任务之间共享同一个角色.

出现心情计算错误时需要：
- 在游戏内后宅查看心情最低的角色的心情值，手动填入 Alas 内的心情设置中.
<hr/>
The following cases can lead to mood calculation errors:

  - Played the game manually, Alas could not track.
  - Sinking ship when farming will reduce 10 emotions.
  - The setting in Alas do not match the setting in game, such as setting the second floor of the dorm but forgetting to put one into the second floor.
  - Share the same ship between multiple tasks.

Need to be done when a mood calculation error occurs:
- Check the lowest mood value of the ship in the dorm and fill in the mood setting in Alas.

![Not enough fleet emotions](https://user-images.githubusercontent.com/80117830/201313401-1eed6178-bf4d-411d-950e-74ab6fbef1c6.png)

## 没有符合委托要求的角色导致无法开始委托 | No ship matches the required for the commission which cannot be started ([#2460](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/2460))

这是游戏策划的问题: 高级委托在玩家有一艘100级船的时候就会推送, 但委托又不能指派队伍中的角色.

避免这个问题有以下方式：

- 将更多的船提升到 100 级.
- 清空所有困难图编队, 只保留每日困难打的困难图的编队.
- 清空活动 CD 图编队, 只保留要打的图的编队.
- 清空共斗编队, 限界挑战编队等特殊活动的编队（如果有的话）.
<hr/>
This is a problem caused by the game planner: advanced commissions are pushed when the player has a level 100 ship, but commissions cannot be assigned to ships in the fleet.

Avoid this problem by:

- Upgrade more ships to level 100.
- Clear all the hard campaign fleet, only retain the hard campaign fleet to play the daily hard.
- Clear the event CD campaign fleet and keep only the fleet of the campaign to be played.
- Clear the fleet for special events such as Raid (if available).
![](https://user-images.githubusercontent.com/56432386/230404498-2b5a07d8-fd2f-4a32-a80a-4fec6a911dc8.png)
![](https://user-images.githubusercontent.com/56432386/230404599-2ebb89bd-b8f5-4898-b255-99731c64336c.png)
## 月度开荒报错 | Opsi Explore report error([#2511](https://github.com/LmeSzinc/AzurLaneAutoScript/issues/2511))

```log
YYYY-MM-DDTHH:mm:ss.sssZ | WARNING | Zone [xxx|XXXX] locked, neighbouring zones may not have been explored
```

`XXXX` 附近的某个海域无法完成。这通常是因为没有按要求修改游戏设置，特别是 `自律时自动提交道具` 的选项，或者是海域内有模拟战未完成。解决办法：
- 修改 [游戏设置](https://github.com/LmeSzinc/AzurLaneAutoScript#%E4%BF%AE%E6%94%B9%E6%B8%B8%E6%88%8F%E8%AE%BE%E7%BD%AE).
- 将 `上一次完成的区域` 设置清空，重新运行即可.

<hr/>

This is usually due to not modifying the game settings as required, especially the option to `Automatically Submit Items on Auto Search`, or having unfinished practice battles in the sea. Solution:
- Modify [Game Settings](https://github.com/LmeSzinc/AzurLaneAutoScript/blob/master/README_en.md#modify-game-settings).
- Clear `Last Zone Completed`, and just rerun it.

