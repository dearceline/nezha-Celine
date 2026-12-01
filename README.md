# nezha-Celine

Celine 品牌的 Komari Monitor 自定义主题，基于已修复的 v1.2.3 主题版本。

## 安装

1. 下载本仓库根目录的 `nezha-Celine-v1.2.3.zip`。这是可以直接上传 Komari 的安装包，不要上传源码 ZIP。
2. 在 Komari 管理后台的主题管理中上传该 ZIP，选择并启用 `nezha-Celine`。
3. 重新打开面板；如仍显示旧主题，请强制刷新或使用无痕窗口测试。

这是新的主题标识，原主题的后台外观配置不会自动迁移，请在 Celine 主题设置中重新填写。站点标题仍以 Komari 后台的站点设置为准。

## 保留的监控修复

- 使用 AbortController 和定时器处理超时，兼容不支持 AbortSignal.timeout 的移动浏览器。
- Metric API 失败或没有有效数据时回退 common:getRecords。
- 支持 1h、6h、12h、24h、3d、7d、30d 延迟历史及长周期数据聚合。
- 兼容详情和网络图表同时显示的自定义布局：选择周期会主动查询，无需先点重试。
- 保留 v1.1.7 的 fetchService 逻辑和 30 天服务可用性监控。

## 从源码构建

完整源码以 `nezha-Celine-source-v1.2.3.zip` 提供；先解压并进入其中的 `nezha-Celine` 目录。

使用 Node.js 22 或更高版本：

```sh
npm ci
npm run lint
npm run build
```

安装包根目录应包含：

```text
komari-theme.json
preview.png
LICENSE
NOTICE
dist/
```

源码中保留了 GitHub 发布工作流；将源码展开为仓库文件后，可以通过发布 Release 自动构建 Celine 品牌的 ZIP。当前仓库以安装包与源码压缩包方式分发。

## 品牌与开源说明

Celine 是本分支的维护与展示品牌，不代表对上游代码的独占原创声明。上游项目及原始贡献者署名保存在 [NOTICE](NOTICE)，许可证见 [LICENSE](LICENSE)，本分支修改记录见 [CHANGELOG.md](CHANGELOG.md)。

本次重命名只调整主题品牌、链接和设置标识，不改变监控数据处理逻辑。
