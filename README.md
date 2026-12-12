# PGSoft Demo（虚拟积分演示）

独立制作的 Vue 3 + Vite 前端演示项目。仅用于前端开发与交互演示，不是 PG Soft 官方产品，不接入第三方真钱游戏平台。

## 功能
- 中文响应式游戏大厅、分类筛选、搜索
- 演示昵称登录（仅保存在当前浏览器）
- 10,000 初始虚拟积分
- 本地随机积分体验与历史记录
- 重置演示数据

## 本地运行
需要 Node.js 20.19+ 或 22.12+。

```bash
npm install
npm run dev
```

生产构建：
```bash
npm run build
```
构建输出目录为 `dist`。

## Cloudflare Pages 部署
1. 将此项目上传到自己的 GitHub 仓库。
2. Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git。
3. 选择仓库，框架选择 Vue（或 Vite）。
4. Build command：`npm run build`
5. Build output directory：`dist`
6. 点击 Save and Deploy。

## 限制与安全说明
- 当前是纯前端原型，没有真实账号认证、服务器端积分校验或云端数据同步。
- 用户名和积分可由浏览器本地数据修改；不要用于真实账户、资产或奖品。
- 不含真钱投注、充值、提现、赔率承诺或真实 PGSoft 游戏接口。
- 游戏标题、图标和随机交互均为示例素材；使用品牌、游戏素材或第三方接口前须确认授权。
