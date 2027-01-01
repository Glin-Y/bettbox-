# bettbox- 斗鱼 App 去广告规则

适用于 **Bettbox**（mihomo 内核）的斗鱼 App 去广告规则集。

## 订阅地址

- GitHub Raw：
  `https://raw.githubusercontent.com/Glin-Y/bettbox-/main/douyu-ads.yaml`
- jsDelivr 备用（国内更稳）：
  `https://cdn.jsdelivr.net/gh/Glin-Y/bettbox-@main/douyu-ads.yaml`

AdGuard 格式：

- GitHub Raw：
  `https://raw.githubusercontent.com/Glin-Y/bettbox-/main/douyu-ads-adguard.txt`
- jsDelivr 备用：
  `https://cdn.jsdelivr.net/gh/Glin-Y/bettbox-@main/douyu-ads-adguard.txt`

## AdGuard 使用

AdGuard 安卓版：设置 → 过滤器 → 自定义过滤器 → 添加自定义过滤器，粘贴上面的 AdGuard 订阅地址。

AdGuard Home / AdGuard DNS：过滤器 → DNS 封锁清单 → 添加封锁清单，粘贴同一地址。

规则集里已用 `@@||域名^` 放行 4 个 P2P 直播加速域名，配合 AWAvenue 等规则集使用时不会误拦导致进房变慢。

## Bettbox 配置

在配置文件中加入：

```yaml
rule-providers:
  douyu-ads:
    type: http
    behavior: classical
    format: yaml
    url: "https://raw.githubusercontent.com/Glin-Y/bettbox-/main/douyu-ads.yaml"
    path: ./ruleset/douyu-ads.yaml
    interval: 86400

rules:
  # 先放行斗鱼 P2P 直播加速域名，避免被通用规则误杀导致进直播间变慢
  - DOMAIN-SUFFIX,dyp2p-ali.douyucdn.cn,DIRECT
  - DOMAIN-SUFFIX,dyp2p-hw.douyucdn.cn,DIRECT
  - DOMAIN-SUFFIX,p2pchunk-table.douyucdn.cn,DIRECT
  - DOMAIN-SUFFIX,p2plive-ali.douyucdn.cn,DIRECT

  - RULE-SET,douyu-ads,REJECT
```

`RULE-SET,douyu-ads,REJECT` 必须放在 AWAvenue 等通用广告规则集之前。若 raw 地址拉取失败，把 `url` 换成上面的 jsDelivr 地址。

## 拦截内容

- 广告投放 / RTB / DSP：`ad.douyu.com`、`ads.douyu.com`、`dsp.douyu.com`、`ad.douyu.tv`、`ads.douyu.tv`、`rtbapi.douyucdn.cn`
- 游戏中心 / 活动推广：`wan.douyu.com`、`bjfesdk.douyucdn.cn`
- 统计 / 埋点 / 推送：`msg.douyu.com`、`dotcounter.douyucdn.cn`、`dotserver.douyucdn.cn`、`dotcounter.douyutv.com`

设计取舍：

- 只拦斗鱼自有广告域名，不重复收录穿山甲、优量汇等第三方 SDK 域名，避免 SDK 等超时重试拖慢进房。
- 拦截策略使用 `REJECT` 而非 `REJECT-DROP`，失败返回更快。
- 放行 4 个 P2P 直播加速域名，防止被 AWAvenue 规则集误杀。

## 注意

- `msg.douyu.com` 被拦后可能影响推送/消息通知，异常时从规则集删除该行。
- `cs-op.douyucdn.cn`（点播封面）、`club-img.douyucdn.cn`（鱼吧图片）、`gift.douyucdn.cn`（礼物图标）默认不启用，可在 `douyu-ads.yaml` 中取消注释。
- 同域接口返回的广告（如 `api.douyu.com`）无法用域名规则拦截，需要 MITM 改写或模块处理。
