# 抖音解析 Worker 部署说明（个人自用）

上游项目：jiuhunwl/short_videos（非商业许可，仅限个人学习，禁止商用与交易）。
本部署只用其中的抖音 Cloudflare Workers 版：`api/douyin-cloudflare workers/workers.js`，
并加了访问口令校验（上游原版无鉴权）。

## 部署

- Cloudflare Workers Builds：构建命令留空，部署命令 `npx wrangler deploy`
- Worker 名：`dy`；自定义域名：`dy.siocig.kdns.fr`；workers.dev 地址关闭
- 部署后在 Cloudflare 控制台 → Workers → dy → 设置 → 变量和机密，
  新增 Secret `API_TOKEN`，值填自己定的口令（不要写进代码、仓库或聊天）。
  未设置口令时接口返回 503，不会裸奔公开。

## 使用

把抖音分享链接（或整段分享文案）放进 `url` 参数，口令二选一：

- 请求头：`X-API-Key: 你的口令`（推荐）
- 查询参数：`key=你的口令`（手机浏览器手动测试方便，但会留在浏览器历史里）

示例（把口令和链接换成自己的）：

```
https://dy.siocig.kdns.fr/?key=你的口令&url=https://v.douyin.com/xxxxxx/
```

返回 JSON：`code=200` 时 `data.url` 是无水印原画直链（带签名、会过期），
`data.cover` 封面，`data.author` 作者，`data.music` 背景音乐，
图集看 `data.images`，实况看 `data.live_photo`。

## 注意

- 同步上游更新时，`workers.js` 里的口令校验改动可能被覆盖，同步后先检查再部署。
- 抖音风控可能导致偶发 500，换个时间或链接重试。
