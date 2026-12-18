# BandClass-WearStore

BandClass 伪表盘（手表表盘）安装包的官方商店仓库。表盘包是一个 **ZIP 压缩包**，根目录必须包含 `style.json`，其余为图片资源。

本仓库支持两种格式：

- **v1（经典布局）**：颜色 / 对齐 / 显隐 / 进度条，布局固定。
- **v2（自由布局，新增）**：时间/日期/倒计时/文字/图片可任意百分比定位，时间支持 0-9 数字图片自定义字形。

---

## 格式 v1（经典布局，向后兼容）

`style.json` 支持字段：

| 字段 | 说明 |
|---|---|
| `theme` | ocean / mint / amber / rose / violet / teal |
| `backgroundColor` / `primaryColor` / `secondaryColor` / `accentColor` | `#RRGGBB` 颜色 |
| `align` | `left` / `center` / `right` |
| `verticalPosition` | `top` / `center` / `bottom` |
| `backgroundImage` | 背景图相对路径 |
| `backgroundOpacity` | 0–100 |
| `cornerRadius` | 圆角 |
| `showClock` / `showDate` / `showSeconds` | 显隐开关 |
| `progress` | 对象：`enabled` / `color` / `opacity` |

完整示例见 `testThemes/ZWearTheme`。

---

## 格式 v2（自由布局，本次新增）

在 `style.json` 顶层声明 `"schema": 2` 和 `"layout": "free"` 即启用自由布局。此时经典布局字段除 `background*` 外均忽略，画面完全由 `elements` 数组驱动。

### 顶层字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 表盘名称 |
| `version` | string | 表盘版本 |
| `schema` | number | 固定 `2` |
| `layout` | string | 固定 `free` |
| `backgroundImage` | string | 背景图相对路径 |
| `backgroundOpacity` | number | 0–100 |
| `backgroundColor` | string | `#RRGGBB` |
| `elements` | array | 元素列表 |

### 坐标系

所有元素用 **百分比坐标**（0–100），一套配置自适应四种屏幕：

| 屏幕 | shape | 分辨率 |
|---|---|---|
| Pro 方屏 | rect | 390×450 |
| 胶囊屏 | pill-shaped | 192×490 |
| 圆屏 | circle | 454×454 |
| Redmi 方屏 | rect | 480×480 |

### 元素字段

| 字段 | 说明 |
|---|---|
| `id` | 唯一标识 |
| `type` | `image` / `time` / `date` / `countdown` / `course` / `text` / `progress` |
| `x` `y` `w` `h` | 百分比位置与尺寸 |
| `z` | 层级（越大越靠上） |
| `opacity` | 0–100 |
| `align` | `left` / `center` / `right` |
| `color` `fontSize` `bold` | 文本样式（字号基于 480 设计稿 px） |
| `format` | 时间/日期格式 |
| `render` | `images` 表示用数字图片渲染 |
| `digitImages` | 字符→图片相对路径映射，如 `{"0":"digits/0.png",":":"digits/colon.png"}` |
| `src` | `type=image` 时的图片相对路径 |
| `content` / `text` | `type=text` 的内容源与固定文字 |

**时间数字图片**：给 `time`/`date`/`countdown` 元素设置 `"render": "images"` 并提供 `digitImages`（至少含 `0`-`9`），渲染时按当前时间逐字符拼接图片，可实现任意自定义字形。未提供映射的字符按空格占位。

完整规范见制作器仓库 [`BCWatchFaceFactory/docs/WATCHFACE_FORMAT_V2.md`](https://github.com/CHEN-EXE/BCWatchFaceFactory/blob/main/docs/WATCHFACE_FORMAT_V2.md)。

### v2 示例

`testThemes/V2Demo` 是完整的 v2 示例（数字图时钟 + 日期 + 倒计时 + 课程名 + 装饰图），对应安装包 `testThemes/V2Demo.zip`。

---

## 制作工具

推荐用 [BCWatchFaceFactory](https://github.com/CHEN-EXE/BCWatchFaceFactory)（Vue + Vite + Naive UI）可视化制作：导入图片自动压缩、四种屏幕预览、拖拽定位、数字图绑定、一键导出 ZIP。

## 注意事项

- 图片使用与扩展名一致的 JPEG / PNG，建议按 480 像素宽度导出。
- 完整 ZIP 建议控制在 64 KB 内（快应用端硬上限 2 MB）。
- 更新示例文件后请同步重建对应的 `package.zip` / `V2Demo.zip`。
