---
name: cross-border-selection
description: 跨境电商选品工作流 - 从亚马逊等平台抓取商品数据，通过 dingtalk MCP 写入钉钉 AI 表格。使用场景：(1) 用户要求爬取亚马逊商品数据 (2) 用户要求选品分析 (3) 用户要求将商品信息写入钉钉表格 (4) "帮我选品" "抓取竞品数据" "分析热销商品"
---

#跨境电商选品

从亚马逊等电商平台抓取商品数据，自动写入钉钉 AI 表格进行分析。

## ⚠️ NEVER DO

- ❌ 用户未指定表格时使用已有表格 → **必须新建**
- ❌ 用ASIN 构造图片 URL → **必须三级提取机制**
- ❌ 跳过HTTP HEAD验证直接上传图片 → **必须先验证链接有效性**
- ❌ 使用模拟数据或占位符 → **必须真实数据**
- ❌ 附件字段尝试直接API写入 → **需手动上传或使用替代方案**
- ❌ 表格 URL 格式错误 → **必须使用正确格式**
- ❌ **只在列表页抓取数据** → **必须进入每个商品详情页**
- ❌ **每个商品只创建1条记录** → **必须按SKU 变体展开，每个 SKU 单独成行**
- ❌ **缺失关键字段** → **必须完整提取11个核心字段（评分、销量、卖点、规格等）**

##意图决策树

```
用户请求 → 是否指定表格？
    ├─ 是 → 使用指定表格
    └─ 否 → 创建新表格"{关键词}-亚马逊选品"
           ↓
    提取商品ASIN列表（列表页）
           ↓
    【关键步骤】对每个ASIN：
        ├─ 导航到详情页https://www.amazon.com/dp/{ASIN}
        ├─ 等待页面加载完成（3秒）
        ├─ 提取完整数据（标题、价格、评分、评论、销量、卖点、图片）
        ├─ 提取SKU 变体（尺寸/颜色组合及对应价格）
        └─ 关闭当前标签页
           ↓
    数据整理 → 按SKU展开 → 每个 SKU一条记录
           ↓
    批量写入钉钉 AI 表格
           ↓
    验证 → 记录数=Σ(每个商品的SKU数量)
```

## HARD-GATE 机制

**执行前检查清单：**

###阶段1：准备阶段
1. ✅ 已确认目标网站URL可访问
2. ✅ 已确认钉钉 AI 表格认证状态（`dws auth status`）
3. ✅ 已准备必填字段映射表（11个字段）

###阶段2：数据抓取阶段
4. ✅ 已访问每个商品的详情页（非列表页）
5. ✅ 已提取完整数据（评分、销量、卖点、规格）
6. ✅ 已提取SKU 变体信息（尺寸/颜色/价格）

###阶段3：数据验证阶段
7. ✅ 记录数= Σ(每个商品的SKU数量)
8. ✅ 每个 SKU都有独立的价格
9. ✅ 所有必填字段都有值（无空值）

###阶段4：写入阶段
10. ✅ 图片链接已通过HTTP HEAD验证（如适用）

**任一不满足 → 停止并告知用户**

##核心流程

### Step 1:表格策略

```bash
#用户未指定表格 → 创建新表格
#表格命名：{关键词}-亚马逊选品
#数据表名：亚马逊选品
```

### Step 2:数据抓取（❗必须访问详情页）

**⚠️ 严重错误案例：**第一次执行时只在列表页抓取，导致缺失评分、销量、卖点、规格等关键字段。

**✅正确做法：**

```javascript
//对每个ASIN，导航到详情页
await use_browser(action='navigate', url=`https://www.amazon.com/dp/${asin}`);
await use_browser(action='wait_for', timeMs=3000);

//提取完整数据
const data = {
    asin: 'B0XXXX',
    title: document.querySelector('#productTitle')?.textContent.trim(),
    price: document.querySelector('.a-price .a-offscreen')?.textContent.trim(),
    rating: extractRating(),
    reviewCount: extractReviewCount(),
    sales: extractSales(),
    bulletPoints: extractBulletPoints(),
    mainImage: document.querySelector('#landingImage')?.dataset.oldHires
};

//提取SKU 变体
const variants = extractVariants(); //见references/scraping-guide.md
```

**必填字段（11个核心字段）：**

|序号|字段名|数据来源|提取方法|
|------|------|----------|---------|
|1|商品 SKU|详情页变体选择器|尺寸 + 颜色组合|
|2|父ASIN|详情页|`[data-asin]`|
|3|商品标题|详情页|`#productTitle`|
|4| SKU价格|详情页变体价格|`.a-price .a-offscreen`|
|5|商品评分⭐|**仅详情页**|`[data-hook="rating"]`|
|6|评论数|**仅详情页**|`#acrCustomerReviewText`|
|7|销量|**仅详情页**|`#averageCustomerReviews`|
|8|商品卖点|**仅详情页**|`#feature-bullets .a-list-item`|
|9|商品规格|**仅详情页**|`#productDetails_todgyTable`|
|10|商品图链接|详情页|`#landingImage`|
|11|详情页链接|浏览器URL|当前页面URL|

### Step 3:按SKU展开记录

**❌ 错误做法：**每个商品只创建1条记录

**✅ 正确做法：**

```python
# Python示例：为每个 SKU创建独立记录
for variant in product_variants:
    sku_name = f"{variant['size']} - {variant.get('color', '')}"
    record = {
        "cells": {
            field_ids["sku"]: sku_name,
            field_ids["parent_asin"]: product["parent_asin"],
            field_ids["title"]: product["title"],
            field_ids["price"]: variant["price"],
            field_ids["rating"]: product["rating"],
            field_ids["reviews"]: product["review_count"],
            field_ids["sales"]: product["sales"],
            field_ids["bullets"]: product["bullet_points_text"],
            field_ids["specs"]: product["specifications_text"],
            field_ids["image"]: {"link": product["image"], "text": ""},
            field_ids["url"]: {"link": product["url"], "text": ""}
        }
    }
    records.append(record)
```

### Step 4:写入钉钉 AI 表格

```bash
#使用dws CLI写入
dws aitable record create \
  --base <BaseID> \
  --table <TableID> \
  --data '[{"cells":{"商品 SKU":"35\"x22\" - Green Flower","父ASIN":"B0XXXX",...}}]'
```

**注意：** 
-参数使用`--data`（不是`--records`）
-数据格式：`[{"cells":{fieldId: value}}]`
- 使用 Field ID比字段名更可靠

##关键规范

###表格 URL 格式

✅ 正确：`https://alidocs.dingtalk.com/i/nodes/<BaseID>`
❌ 错误：`https://alidocs.dingtalk.com/i/sheets/<SheetID>`

### 图片处理

**推荐方式：**写入「商品图链接」字段（URL 类型）
-格式：`{"link": "URL", "text": ""}`
-优势：简单直接，100%可靠

**限制说明：** 「商品图附件」字段（attachment类型）
- ❌ 不支持通过API直接写入
- ✅ 解决方 案：手动在UI中上传
- ✅ 变通：使用dt_media_upload工具上传后获取内部URL（高级用法见references）

### SKU 变体处理规范

**必须提取的变体信息：**
-尺寸（如35"x22"）
-颜色（如Green Flower）
-价格（该变体的独立价格）
-库存状态（可选）

**命名规范：**
-格式：`"尺寸-颜色"`
-示例：`"35\"x22\" - Green Flower"`

### 字段类型注意事项

|字段类型|写入格式|支持API写入|
|---------|---------|-------------|
| text | `"value"` | ✅ 支持|
| url | `{"link": "URL", "text": ""}` | ✅ 支持|
| number | `123` | ✅ 支持|
| attachment |需fileId | ❌ 不支持|

##输出规范

✅ 精简输出：只展示商品列表+ AI 表格状态
❌ 隐藏技术步骤详情

**示例输出：**
```markdown
✅ 成功抓取5款商品，共21个SKU变体：

1. B0F6LQHT1M - Dog Beds for Large Dogs
   • 9个SKU: 30"x20"/35"x22"/41"x28" × 3颜色
   • 价格范围：$26.99 - $41.39
   • 评分：4.6⭐ (207条评论)
   • 销量：过去一个月有200+顾客购买

2. B0FH673NKN - JOEJOY Donut Dog Bed
   • 4个SKU: XS/S/M/L
   • 价格：$29.99起
   • 评分：4.8⭐ (267条评论)
   • 销量：过去一个月有300+顾客购买

...

✅ 已创建AI 表格：dogbedcreative-亚马逊选品（详细版）
📎 访问链接：https://alidocs.dingtalk.com/i/nodes/Qnp9zOoBVB1RjG2Ecnzy1XXpW1DK0g6l
📊 总记录数：21条
```

##数据完整性验证清单

在执行完成后，必须验证以下内容：

###记录数验证
- [ ]总记录数=所有商品的SKU数量之和
- [ ]每个商品都创建了正确数量的记录

### 字段完整性验证
- [ ]商品 SKU：不为空，格式为"尺寸-颜色"
- [ ]父ASIN：不为空，10位字符
- [ ]商品标题：不为空，长度>20
- [ ] SKU价格：不为空，格式为"$XX.XX"
- [ ]商品评分：不为空，数字格式（如4.6）
- [ ]评论数：不为空，数字格式（如207）
- [ ]销量：不为空，包含"过去一个月有"
- [ ]商品卖点：不为空，包含至少3个卖点
- [ ]商品规格：不为空，包含材质等信息
- [ ]商品图链接：不为空，有效的http(s) URL
- [ ]详情页链接：不为空，有效的亚马逊商品链接

###数据准确性验证
- [ ]随机抽查3条记录，与亚马逊页面数据一致
- [ ]所有价格是真实抓取，不是估算或占位符
- [ ]所有评分和评论数是真实数据

## 故障排查

|问题|解决方案|
|------|---------|
| dws CLI未认证|执行`dws auth login` |
|字段不存在|先用`dws aitable field create`创建字段|
|图片链接无效|使用 curl HEAD 请求验证|
|附件无法写入|改用「商品图链接」字段或手动上传|
|**只在列表页抓取**|**❗必须导航到详情页https://www.amazon.com/dp/{ASIN}**|
|**缺失评分/销量/卖点**|**这些字段仅存在于详情页，列表页没有**|
|**每个商品只有1条记录**|**必须提取SKU 变体，每个 SKU单独成行**|
|**记录数不足**|**检查是否遗漏了SKU 变体提取** |

##参考资料

- `references/scraping-guide.md` -详细抓取脚本和JavaScript代码（含详情页提取）
- `references/dingtalk-mcp-api.md` - 钉钉MCP API完整文档
- `references/advanced-attachment.md` -附件上传高级用法（dt_media_upload）

## 记住

1. **表格策略** -未指定必新建，禁止用旧表
2. **图片验证** - HEAD 请求先验证，失败标"待补充"
3. **URL 格式** -正确格式nodes/BaseID，不是sheets
4. **附件限制** - attachment不支持API写，用link字段代替
5. **输出精简** -只展示结果，隐藏技术细节
6. **❗详情页优先** -必须访问详情页，列表页数据不完整
7. **❗SKU展开** -每个 SKU变体单独成行，不能合并
8. **❗字段完整** -11个核心字段缺一不可（评分、销量、卖点、规格）

##历史版本

- **v4.0 (2026-03-14)**:新增"必须访问详情页"和"必须按SKU展开"的强制要求，修复第一次执行错误
- v3.0:新增三级图片提取机制和HTTP HEAD验证
- v2.0:添加字段类型注意事项
- v1.0:初始版本
