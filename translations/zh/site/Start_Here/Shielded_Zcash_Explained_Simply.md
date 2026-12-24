<a href="https://github.com/zechub/zechub/edit/main/site/Start_Here/Shielded_Zcash_Explained_Simply.md" target="_blank">
  <img src="https://img.shields.io/badge/Edit-blue" alt="编辑页面"/>
</a>

# 屏蔽 Zcash，简明解读

## 简而言之

- 在透明的 blockchain 上，任何人都能查询一个地址、查看余额并追踪资金流向。屏蔽 Zcash 会隐藏**发送方、接收方和金额**，同时网络仍能验证每笔支付是否有效。
- 从地址就能看出你在哪一边：`t` 是公开的，`u1` 和 `zs` 是屏蔽的。
- 屏蔽 ZEC 存放在 **pool** 中。目前主要的 pool 是 **Ironwood**。Orchard 只能支出，资金正在迁移到 Ironwood。
- 你不必自己选 pool。分享一个统一地址（Unified Address，`u1...`），其余交给钱包处理。
- 从交易所提的 ZEC 通常是透明的。**先屏蔽，再支出。**
- 手续费很低，按操作计费，而且人人可见——即使是完全屏蔽的支付也一样。

---

## 适合哪些人

- 想弄清自己的资金到底私不私密的新 ZEC 持有者
- 曾从交易所提 ZEC、但不确定隐私状况有何变化的人
- 需要一个页面先链接给读者、再引导他们看更深入内容的作者和版主

<br/>

## “屏蔽”是什么意思

在透明的 blockchain 上，每笔交易都会留下公开记录。任何人都能查询一个地址、查看其中的金额，并追踪资金来自哪里、之后流向何处。支付完成后，这条记录仍会一直公开。

Zcash 让你有选择。**透明** ZEC 的运作方式类似 Bitcoin，任何人都能用区块浏览器追踪。**屏蔽** ZEC 则对公众隐藏发送方、接收方和金额。

网络仍需确认两件事：发送方确实拥有这些资金，而且这些资金没有被重复支出。Zcash 用[零知识证明](/zcash-tech/zk-snarks)来做这项检查。每笔屏蔽支付都附带一份证明，表明它遵循规则；网络可以验证这份证明，而无需查看支付内容。这种隐私不来自混币器或第三方服务，而是内置于协议之中。

<br/>

## 从地址就能看出你在哪一边

| 地址前缀 | 地址类型 | 私密吗？ |
|---|---|---|
| `u1` | 统一地址（Unified Address）。一个地址可包含多个接收地址，包括屏蔽接收地址 | 是，前提是从屏蔽余额支付 |
| `zs` | Sapling 屏蔽地址 | 是 |
| `t` | 透明地址 | 否。运作方式类似 Bitcoin |
| `tex1` | 透明交易所（TEX）地址，部分交易所用于充值收款 | 否。向该地址付款是公开的 |

尽量分享你的统一地址。向它付款的钱包会选它支持的最佳接收地址，你就不用操心 pool 了。

了解更多，请参阅[统一地址](/using-zcash/unified-addresses)、[TEX 地址](/using-zcash/transparent-exchange-addresses)和[谁能看到你的 Zcash payment？](/start-here/who-can-see-your-zcash-payment)。

<br/>

## 屏蔽 ZEC 存放在哪里：各个 pool

Zcash 把资金存放在不同的**价值 pool** 中。每个 pool 都有自己的密码学机制，网络会追踪每个 pool 里存放的价值总量。

| Pool | 状态 | 对你意味着什么 |
|---|---|---|
| **Ironwood** | 当前主要的屏蔽 pool，自 2026 年 7 月 28 日起上线（NU6.3） | 新的屏蔽 ZEC 会进入这里。当前的钱包会自动使用它 |
| **Orchard** | 自 Ironwood 上线起仅可支出 | 资金可以转出，但不能再有新资金转入。用钱包的迁移流程把它们转到 Ironwood |
| **Sapling** | 仍在使用 | `zs` 地址仍可使用，许多钱包也仍支持 |
| **Sprout** | 已停用 | 2016 年最初的 pool。自 NU7 起，Sprout 资金无法再在 Mainnet 上转移 |
| **透明** | 活跃 | 公开，类似 Bitcoin |

为什么要建新的 pool？2026 年 5 月，一位研究人员在 Orchard 的证明系统中发现了一个缺陷。没有证据表明该缺陷曾被利用，但网络仍基于修正后的电路建了 Ironwood。每枚转入 Ironwood 的币都会经过一个名为 turnstile 的公开检查点，因此任何人都能确认没有 ZEC 被伪造。

如需全面了解，请参阅[Zcash 价值 pool](/using-zcash/shielded-pools)和 [Ironwood](/zcash-tech/ironwood)。

<br/>

## 如何把你的 ZEC 屏蔽起来

**如果你的交易所支持屏蔽提币：**直接提币到钱包里的 `u1` 地址，你的 ZEC 到账时就是屏蔽状态。

**如果你的交易所只能提币到透明地址：**先提币到钱包的透明地址，再把资金屏蔽起来。[ZODL](https://zodl.com) 和 [Zingo!](https://www.zingolabs.org/) 等钱包可以屏蔽转入的透明资金，有些还会自动屏蔽。务必在支出任何资金之前完成这一步。

**如果你在 Orchard 里还持有资金：**用钱包内置的迁移功能把资金转到 Ironwood。

想查哪些交易所支持哪些地址类型，请参阅[托管交易所](/using-zcash/custodial-exchanges)；分步骤视频请参阅[如何私密地使用 ZEC](/guides/using-zec-privately)；恢复旧钱包请参阅[找回资金](/using-zcash/recovering-funds)。

<br/>

## 手续费简述

Zcash 手续费不取决于你发送的金额，而取决于一笔交易包含多少个称为**逻辑操作**的组成部分。这项规则来自 [ZIP 317](https://zips.z.cash/zip-0317)。

自区块 3,590,000（2026 年 11 月 19 日）起，根据 [ZIP 2009](https://zips.z.cash/zip-2009)，每个操作的手续费为 **1,000 zatoshis**。一笔简单支付需付 2,000 zatoshis，即 0.00002 ZEC。组成部分更多的交易手续费也更高——例如，钱包合并许多笔小额转入时，每一笔都要付费。

让钱包来设手续费，并保持钱包更新。手动设的手续费可能会泄露你用的是哪款钱包软件。详情请参阅 [Zcash 手续费](/using-zcash/transactions#zcash-fees)。

<br/>

## 常见的隐私泄露错误

- **直接从透明余额支出。**交易所提币通常进入 `t` 地址，从那里支出的任何资金都是公开的。先屏蔽，再支出。
- **以为付到统一地址就一定私密。**如果发送方只能发透明 ZEC，资金就会进入你的透明接收地址，这笔支付也是公开的。事后再把它屏蔽起来。
- **屏蔽后又以相同金额取消屏蔽。**ZEC 转入或转出屏蔽 pool 时，金额是公开的：如果 3.17 ZEC 转入，一小时后又有 3.17 ZEC 转出，观察者就能把两者关联起来。
- **把 Orchard 资金一次性大额转出。**每次从 Orchard 转出都会显示金额。让钱包分批、错开时间迁移。
- **把同一个地址给所有人。**两个给你付过款的人可以互相核对。给每位发送方一个钱包新生成的统一地址。
- **随意分享 viewing key。**viewing key 一旦给出就无法撤回；任何持有它的人，在该地址存续期间都能读取其信息。
- **发截图。**截图里的余额、完整地址、备忘录和二维码，会把屏蔽提供的保护抵消掉。
- **忘了公开即永久。**付款一旦发出，就没法再让它变私密。

<br/>

## 实际操作

1. 从[钱包列表](/using-zcash/wallets)中选一款支持 Ironwood、且默认启用屏蔽的钱包。
2. 用统一地址（`u1`）接收 ZEC。
3. 如果 ZEC 进入了透明地址，支出前先把它屏蔽起来。
4. 对方只要有屏蔽地址或统一地址，就尽量付到那些地址。
5. 用钱包的迁移流程，把 Orchard 余额转到 Ironwood。

<br/>

## 相关页面

- [谁能看到你的 Zcash payment？](/start-here/who-can-see-your-zcash-payment)
- [Zcash 价值 pool](/using-zcash/shielded-pools)
- [Ironwood](/zcash-tech/ironwood)
- [统一地址](/using-zcash/unified-addresses)
- [交易与手续费](/using-zcash/transactions)
- [如何私密地使用 ZEC](/guides/using-zec-privately)
- [可替代性，简明解读](/start-here/fungibility-explained-simply)
- [钱包](/using-zcash/wallets)
