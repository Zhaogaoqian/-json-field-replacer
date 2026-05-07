# JSON 字段批量替换工具

一个纯前端实现的 JSON 字段批量替换工具，支持从 Excel 读取替换数据，完全在本地浏览器运行，无需上传数据到服务器。

## ✨ 功能特点

- 🔒 **完全本地运行** - 无需上传数据到服务器，保护数据隐私
- 📊 **Excel 数据导入** - 支持 .xlsx 格式文件
- 🔄 **两种替换模式** - 顺序替换 & 按唯一键匹配替换
- 🎯 **灵活字段路径** - 支持任意 JSON 结构和字段路径
- 👁️ **替换预览** - 对比替换前后的 JSON 内容
- 📝 **详细日志** - 记录每一步操作，方便排查问题

## 🚀 使用方法

1. **打开工具**
   ```bash
   # 直接用浏览器打开 index.html
   open index.html
   ```

2. **选择替换模式**
   - **顺序替换**：JSON 第 N 条 ↔ Excel 第 N 行，依次对应
   - **按唯一键匹配**：根据唯一键（如 id、mark）精准匹配

3. **上传 JSON 文件** 或直接粘贴 JSON 内容

4. **上传 Excel 文件**（.xlsx 格式）
   - 顺序替换模式：第一列为序号，第二列为替换内容
   - 键匹配模式：第一列为唯一 ID，第二列为替换内容

5. **输入字段路径**
   - 简单字段名：`remindDesc`
   - 数组字段：`ruleTaskList[*].remindDesc`
   - 具体索引：`ruleTaskList[0].remindDesc`
   - 多层嵌套：`data.ruleTaskList[*].remindDesc`

6. **点击"开始替换"**，查看结果并下载

## 📋 字段路径语法

| 语法 | 说明 | 示例 |
|------|------|------|
| `fieldName` | 简单字段名 | `title` |
| `array[*].field` | 数组所有元素 | `ruleTaskList[*].remindDesc` |
| `array[n].field` | 数组特定索引 | `ruleTaskList[0].remindDesc` |
| `a.b.c` | 多层嵌套 | `data.config.version` |

## 🛠️ 技术栈

- 纯 HTML + CSS + JavaScript
- [SheetJS/xlsx](https://github.com/SheetJS/sheetjs) - Excel 文件解析

## 📝 示例数据

### 示例 JSON
```json
{
  "data": {
    "ruleTaskList": [
      {
        "id": "806e9eae7f18",
        "mark": "morning_reminder_1",
        "remindDesc": "早上好！记得喝水哦~",
        "sendTime": 7
      }
    ]
  }
}
```

### 示例 Excel（顺序替换模式）
| 序号 | 替换内容 |
|------|----------|
| 1 | 新的提醒文案1 |
| 2 | 新的提醒文案2 |

### 示例 Excel（键匹配模式）
| 唯一ID | 替换内容 |
|--------|----------|
| 806e9eae7f18 | 新的提醒文案1 |

## 🔧 本地开发

```bash
# 克隆仓库
git clone https://github.com/yourusername/json-field-replacer.git

# 进入目录
cd json-field-replacer

# 用浏览器打开
open index.html
```

## 📄 许可证

MIT License
