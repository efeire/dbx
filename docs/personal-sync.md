# 自用分支同步基线

`codex/personal-integration` 最近一次整合使用了下列公开来源。每行记录已处理的完整 Git 提交。

| 来源 | 主题 | 已处理到 |
| --- | --- | --- |
| [上游 main](https://github.com/t8y2/dbx/tree/main) | 上游基线 | `94a57da4eb46242b57cc95c4db4fb0ed995136e1` |
| [#16642](https://github.com/t8y2/dbx/pull/16642) | 设置、字体和翻译 | `696b9ee777d05c96f4ba64a45fa414a898b9d81d` |
| [#16647](https://github.com/t8y2/dbx/pull/16647) | 连接保存与写入目标 | `c43e8359c2e3bf7fa660849f66f864636e31df27` |
| [#16651](https://github.com/t8y2/dbx/pull/16651) | 导航、补全和菜单 | `744ea9d8aee9675f04a7f41a36d34e1f1bd53a40` |
| [#16652](https://github.com/t8y2/dbx/pull/16652) | 执行与调试工作区 | `50935f374d1e5881dbaef0b928a245acff57bbe9` |
| [#16653](https://github.com/t8y2/dbx/pull/16653) | 导出与结果分页 | `b4d104efe3255e375a68b1ee2387503e295b3635` |
| [#16681](https://github.com/t8y2/dbx/pull/16681) | Windows 拖入文件身份核验 | `53d68899163c3d08d69fa1f9816f78a2bb69d94f` |
| [#16682](https://github.com/t8y2/dbx/pull/16682) | 虚谷表结构复制 | `bdfaec915c321ca8b8a2c7fcd872b86fc0cb7a63` |

下次同步从每行记录的提交比较到该来源的新提交。PR 重建或改写历史后，分别比较新旧补丁相对各自上游基线的差异。合入增量并验证后，在同一提交中更新对应行。PR 合入上游后，核对上游最终行为，再从待跟踪表中移除该行。
