# 健身月报一图流

每月 1 号由定时任务生成：从 Notion「减肥日记」统计上个月数据 → 写 `data-YYYY-MM.json`（放在会话临时目录，不进仓库）→ 渲染 PNG。

```
python3 make_onepager.py data-YYYY-MM.json onepager-YYYY-MM.html
node shot.js "$PWD/onepager-YYYY-MM.html" "$PWD/月报-YYYY-MM.png"
```

json 字段：
- `month` "YYYY-MM"，`title`，`goal` {weight, waist}，`trueTDEE`
- `daily`: [["MM-DD", 晨重, 腰围, 摄入kcal, 蛋白g], …]，缺失写 null
- `activity`: {"DD": [类型, 标签]}，类型 S=力量 B=篮球 H=徒步 SB=力量+篮球 W=仅步行 R=休息 N=无记录
- `kpi`: [[标题, 数值, 单位, 说明]] ×4；`strength`: [[动作, 基准, 本月最好, up2|up|eq|new]]
- `stats`: [[标题, 数值, 说明]] ×4；`issues`、`next`: 字符串列表

健康数据（json、png）不要提交到本仓库。
