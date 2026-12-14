# 解旭东的个人网站

一个用于域名备案的简洁静态页面，部署在 EdgeOne Pages。

## 目录结构

```
.
├── index.html    # 网站首页（唯一页面，所有样式内联）
├── .gitignore    # Git 忽略规则
└── README.md     # 本说明文件
```

## 本地预览

直接用浏览器打开 `index.html` 即可，无需安装任何依赖。

## 修改内容

### 网站名称

编辑 `index.html` 第 109 行的 `<h1>` 标签内容。

### 备案号

**当前状态：尚未提交备案申请，页面不显示任何备案号。**

备案通过后，打开 `index.html` 底部的 `footer` 区域，按注释说明取消对应代码的注释，并把示例号码替换为真实备案号，例如：

```html
<a href="https://beian.miit.gov.cn/" target="_blank" rel="nofollow">京ICP备12345678号-1</a>
```

格式：`省份简称 + ICP备 + 8位数字 + 号 - 网站序号`

> 注意：备案号必须保留指向 `https://beian.miit.gov.cn/` 的链接，且切勿在拿到真实号码前填写虚假号码。

公安备案（可选）：同样在 `footer` 注释中，取消对应代码注释并填写真实号码。

## 部署方式

代码托管在 GitHub，通过 EdgeOne Pages 自动部署：

1. 在 EdgeOne Pages 创建项目，选择「导入 Git 仓库」并授权 GitHub。
2. 选中本仓库，构建配置如下：
   - 生产分支：`main`
   - 构建命令：留空（纯静态无需构建）
   - 输出目录：`./`（根目录）
   - 安装命令：留空
3. 点击「开始部署」，等待 1-2 分钟即可通过默认域名访问。

## 日常更新

```bash
git add .
git commit -m "更新网站内容"
git push
```

推送到 `main` 分支后，EdgeOne Pages 会自动重新部署，无需手动操作。

## 域名说明

- 现阶段使用 EdgeOne 分配的默认域名（形如 `xxx.edgeone.app`），无需备案。
- 绑定自定义域名且加速区域包含中国大陆时，必须先完成 ICP 备案。
