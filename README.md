# 🌍 Timezone Clock

一个美观的数字时钟应用，可以显示全球多个时区的实时时间。

## ✨ 功能特点

- ⏰ **实时时钟更新** - 每秒更新一次
- 🌐 **17个主要时区** - 包括 UTC、美国、欧洲、亚洲、大洋洲等
- ➕ **动态添加时区** - 从下拉菜单选择并添加任意时区
- ❌ **删除时区** - 随时移除不需要的时区
- 💾 **本地存储** - 自动保存你的时区选择
- 📱 **响应式设计** - 完美适配手机、平板和桌面设备
- 🎨 **现代化 UI** - 优雅的渐变背景和流畅动画

## 🚀 快速开始

### 在线使用
1. 直接在浏览器中打开 `index.html` 文件
2. 无需任何依赖或服务器配置

### 本地运行
```bash
# 克隆仓库
git clone https://github.com/Jason1306/timezone-clock.git
cd timezone-clock

# 用浏览器打开
open index.html  # macOS
start index.html # Windows
xdg-open index.html # Linux
```

## 📋 支持的时区

| 时区代码 | 城市/地区 | 时区标识 |
|---------|---------|---------|
| UTC | 协调世界时 | UTC |
| EST | 美国东部时间 | America/New_York |
| CST | 美国中部时间 | America/Chicago |
| MST | 美国山地时间 | America/Denver |
| PST | 美国太平洋时间 | America/Los_Angeles |
| GMT | 伦敦 | Europe/London |
| CET | 中欧时间 | Europe/Paris |
| IST | 印度标准时间 | Asia/Kolkata |
| JST | 日本标准时间 | Asia/Tokyo |
| AEST | 澳大利亚东部时间 | Australia/Sydney |
| NZST | 新西兰 | Pacific/Auckland |
| HKT | 香港 | Asia/Hong_Kong |
| SGT | 新加坡 | Asia/Singapore |
| BRT | 巴西时间 | America/Sao_Paulo |
| SAST | 南非 | Africa/Johannesburg |
| GST | 海湾标准时间 | Asia/Dubai |
| ACST | 澳大利亚中部时间 | Australia/Adelaide |

## 🎯 使用方法

1. **查看时间** - 应用启动时会显示 5 个默认时区的时间
2. **添加时区** - 从下拉菜单选择时区，点击"Add Timezone"按钮
3. **删除时区** - 点击时区卡片上的"Remove"按钮
4. **重置设置** - 点击"Reset to Default"恢复默认时区
5. **保存偏好** - 你的选择会自动保存到浏览器

## 🛠️ 项目结构

```
timezone-clock/
├── README.md          # 项目说明
├── index.html         # 主应用文件（包含全部 HTML、CSS、JavaScript）
└── .gitignore         # Git 忽略文件
```

## 💡 默认显示的时区

- 🌍 UTC（协调世界时）
- 🇺🇸 America/New_York（美国东部）
- 🇬🇧 Europe/London（伦敦）
- 🇯🇵 Asia/Tokyo（日本东京）
- 🇦🇺 Australia/Sydney（澳大利亚悉尼）

## 🌟 技术特点

- 纯 HTML5 + CSS3 + JavaScript
- 使用原生 `Intl.DateTimeFormat` API 处理时区
- 利用 `localStorage` 保存用户偏好
- 无外部依赖，轻量级应用
- 响应式网格布局

## 📝 浏览器兼容性

- ✅ Chrome 24+
- ✅ Firefox 29+
- ✅ Safari 10+
- ✅ Edge 12+
- ✅ Opera 15+

## 🔄 更新日志

### v1.0.0 (2026-06-15)
- 初始版本发布
- 支持 17 个主要时区
- 实现时区动态添加/删除
- 本地存储功能
- 响应式设计

## 💬 反馈与建议

如果你有任何建议或发现了 bug，欢迎提出 Issue 或 Pull Request！

## 📄 许可证

MIT License - 自由使用和修改

---

**享受使用 Timezone Clock！** ⏰✨
