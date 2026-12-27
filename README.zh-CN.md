# ZK Chat · 临时加密聊天室

[English / 协议与完整测试详解](README.md)

Vanilla ES modules/Vite 浏览器前端 + Cloudflare Workers/Durable Objects WebSocket 中继。浏览器生成会话密钥并加解密；支持临时群聊、点击头像私聊、图片和最多 25 MB 文件，5 种主题、15 种语言（中文为正體中文）。当前设计是内存中继，不保存消息历史；不是绝对匿名或独立安全审计承诺。

## 本地首次验证
```bash
npm install
npm run dev:worker
npm test
npm run test:e2e
```
Node 20+，本地 http://127.0.0.1:8787，E2E 需 Playwright Chromium。两个独立测试浏览器加入新房间，同一新测试密码经独立可信渠道传递，对照安全号码后发送非敏感文本。测试群聊、私聊和小型图片/文件，第三个新会话不应获得历史；退出后刷新检查。失败先核对相同密码、安全号码及 WSS/Origin/安全上下文。勿把真实聊天、密码或邀请公开到日志。

## 设计及边界

TLS 传输；PBKDF2 600k + ECDH P-256 + HKDF 派生双边密钥，AES-256-GCM、ECDSA、消息 ID 检查，成员变动轮换 sender key。私聊单独密钥并定向转发，安全号码需要独立比对抵御公钥替换。文件分块与 SHA256 重组校验。流量元信息（IP、时间、成员数量、密文尺寸）仍对中继/Cloudflare 可见；部署所提供的 JS 必须可信，没有逐消息双棘轮。CSP/Origin/限流和内存数据删除是实现设计，不等于抵御全部攻击。详细密钥格式及限制见英语 README。 
源码 `client/src/crypto`, `client/src/core`, `worker/src`, `test/`。生产发布需独立账号和正确目标，`npm run deploy` 修改实际 Worker，本次未执行。勿用真实会话测试。MIT [LICENSE](LICENSE)。
