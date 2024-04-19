# Vanish point and distant point too close

> LmeSzinc 20:45:43
> 
> ![4X{I87JB C HE WI9L)0](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/807ba9f1-a3bb-4e7a-9b4d-b462cc04d70c)
>
> LmeSzinc 20:46:14
>
> 中文就是拟合的灭点和距点过近
>
> LmeSzinc 20:46:57
>
> 灭点和据点是用地图网格线拟合的
>
> LmeSzinc 20:48:41
>
> 拟合失败就是地图的网格线不足
>
> LmeSzinc 20:49:14
> 
> ![760995738-4042247926-34E9F717A32FC3679786472354DA7506](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/6e1e07d2-934d-484b-bcdf-1aa1bbc73b88)
>
> 网格线识别在这里
>
> LmeSzinc 20:49:36
>
> 应该调 INTERNAL_LINES_FIND_PEAKS_PARAMETERS
>
> LmeSzinc 20:50:38
>
> 然后PS打开报错的图片
>
> LmeSzinc 20:50:57
>
> CTRL+SHIFT+U 去色
>
> LmeSzinc 20:52:14
> 
> ![760995738-1231152451-FB7E6F2D026BE2FA1A487C6C8F032B38](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/3cb810c9-9e5b-44d8-bef4-35bbb1409d5a)
>
> 这里的线的颜色是119
>
> LmeSzinc 20:53:08
>
> findpeaks是找峰值，所以图片预处理前会有反色
>
> LmeSzinc 20:53:44
>
> 'height': (150, 255 - 33),
> 就是只能识别灰度 33~105的网格线
>
> LmeSzinc 20:54:19
>
> 要识别119的，就应该把'height': (150, 255 - 33),里的150调低
>
> LmeSzinc 20:56:31
> 
> ![760995738-3915887457-0B0289933C5D851A00EB8C10904F44DF](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/a0cdd8e1-ce9e-483c-a047-191a6fc22112)
>
> 口糊 80 就差不多了

# MAP_ENSURE_EDGE_INSIGHT_CORNER

> LmeSzinc 20:58:10
>
> MAP_ENSURE_EDGE_INSIGHT_CORNER是什么时候设置，在顶部地图边缘被大量遮挡的时候才设置
>
> LmeSzinc 20:59:36
>
> ![760995738-4191664886-916E25FCF75337C02610A7BE773187A4](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/4774bc19-af05-401b-9049-f75acf8b6df5)
>
> 比如这样
>
> LmeSzinc 21:00:45
>
> ![760995738-2195478533-7D45E70B079686BF6EAD48BCA889A421](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/9a99fb06-0ade-4eaf-8a93-8c592f103668)
>
> 或者这样
>
> LmeSzinc 21:02:09
>
> ![760995738-2972546853-3A8958F603D48E49D3A1EAB1713F1216](https://github.com/LmeSzinc/AzurLaneAutoScript/assets/50830808/9669b63e-0b64-4807-a990-bc3b67a89727)
>
> 识别到的边缘就只有这么多
>
> LmeSzinc 21:02:31
>
> 不够作为一条边缘，所以用下边缘来对齐


