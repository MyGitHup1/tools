# My Tools

简洁高效的在线工具箱，所有工具在浏览器本地运行，无需上传文件到服务器。

## 项目结构

```
tools/
├── index.html                  # 首页 - 工具导航入口
├── README.md                   # 项目说明
└── tools/                      # 所有工具存放目录
    ├── hash-compare/           # 文件 Hash 两两对比工具
    │   └── index.html
    ├── color-picker/           # 取色器工具
    │   └── index.html
    ├── qrcode-generator/       # 二维码生成器
    │   └── index.html
    └── json-formatter/         # JSON 格式化工具
        └── index.html
    ├── hv-design/              # 高压电源设计工具箱
    │   └── index.html
    └── bom-organizer/          # BOM 整理工具
        └── index.html
    ├── 555-timer-calc/         # 555 定时器频率计算
    │   └── index.html
    └── resistor-parallel-calc/ # 电阻并联计算器 · 目标反推
        └── index.html
```

## 添加新工具

1. 在 `tools/` 目录下创建新文件夹，如 `tools/my-tool/`
2. 在文件夹中创建 `index.html`
3. 在首页 `index.html` 的 `tools` 数组中添加一条记录：

```javascript
{
    name: "工具名称",
    desc: "工具简介描述",
    icon: '<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="..."/>',
    path: "tools/my-tool/index.html",
    color: "from-green-500 to-green-600",
    tags: ["标签1", "标签2"]
}
```

## 工具列表

| 工具 | 说明 |
|------|------|
| [文件 Hash 两两对比](tools/hash-compare/index.html) | 批量上传文件，计算 MD5/SHA-1/SHA-256 哈希值，自动两两对比找出重复文件 |
| [取色器](tools/color-picker/index.html) | 可视化取色，支持 HSL 面板调节、透明度、HEX/RGB/HSL 格式输出、屏幕取色及颜色历史 |
| [二维码生成器](tools/qrcode-generator/index.html) | 输入文字/链接实时生成二维码，支持尺寸颜色调节、Wi-Fi 名片等快捷模板、PNG 下载 |
| [JSON 格式化工具](tools/json-formatter/index.html) | 在线 JSON 格式化/压缩/校验，语法高亮，Key 排序，节点统计，Ctrl+Enter 快捷格式化 |
| [高压电源设计工具箱](tools/hv-design/index.html) | 四大模块：分压器设计(自动算串联数/标准阻值/功耗)、RC充放电曲线、功率热耗散结温、电容储能TNT当量 |
| [BOM 整理工具](tools/bom-organizer/index.html) | 粘贴物料清单自动分类排序(19类)、统计概览、分类筛选，支持导出CSV/Excel和复制表格 |
| [555 定时器频率计算](tools/555-timer-calc/index.html) | 555 无稳态振荡器：RA/RB/C 实时算频率、周期、占空比，动态电路图与波形，按 NE555/CMOS 切换告警阈值 |
| [电阻并联计算器](tools/resistor-parallel-calc/index.html) | 任意数量电阻并联求总阻；按目标阻值与容差用 E24 反推 1~4 颗组合，手头库存优先、功率与耐压估算 |
