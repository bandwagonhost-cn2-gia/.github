# 搬瓦工CN2 GIA：哪些套餐走CN2 GIA线路、怎么自己验证（附测速脚本）

**搬瓦工CN2 GIA 指的是走中国电信 CN2 GIA 线路的套餐：名字里带 CN2 GIA 的五个系列才是，只叫 KVM PROMO 的是普通线路。** 这五个系列是洛杉矶 CN2 GIA-E、香港、东京、大阪、新加坡。是不是真的走 CN2 GIA，不用听别人说，用一条路由跟踪命令看有没有经过 `59.43` 开头的地址就知道，下面有我们测到的真实结果。CN2 GIA 套餐里买的人最多的是 [40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-cn2)，$89.99/季。

**目录**：[**在售套餐和价格**](#哪些套餐走-cn2-gia在售套餐和价格) · [测速脚本](#先用测速脚本看延迟) · [怎么自己验证](#怎么自己验证是不是-cn2-gia) · [搬瓦工CN2 和 CN2 GIA 的区别](#搬瓦工cn2-和-cn2-gia-有什么区别) · [搬瓦工线路一览](#搬瓦工线路一共有哪几种) · [常见问题](#常见问题)

## 哪些套餐走 CN2 GIA：在售套餐和价格

> [!TIP]
> **拿不准就选性价比优先的 40G CN2 GIA-E：季付 $89.99，三款里每月最省，带宽 2.5G。** 配置优先选 80G CN2 GIA-E（4 GB 内存，月付 $56.99）；延迟优先选 40G 大阪 CN2 GIA（亚洲机房）。

看套餐名字就能分清：名字里带 CN2 GIA 的走 CN2 GIA 线路，KVM PROMO 是普通线路。CN2 GIA 的套餐按最看重的一点选，三款里挑一款：

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">配置优先</th><th width="400" align="center">⭐ 性价比优先 · 推荐</th><th width="400" align="center">延迟优先</th></tr>
</thead>
<tbody>
<tr><td align="center">80G CN2 GIA-E</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">40G 大阪 CN2 GIA</td></tr>
<tr><td align="center">$56.99&nbsp;/&nbsp;月</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$49.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">4 GB 内存 · 80 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">2 GB 内存 · 40 GB 硬盘</td></tr>
<tr><td align="center">CN2 GIA 线路 · 3000 GB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">CN2 GIA 线路 · 500 GB/月</td></tr>
<tr><td align="center">月付 $56.99，不续即停</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">大阪机房，亚洲低延迟</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/10.html?f=gh-cn2">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-cn2">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/44.html?f=gh-cn2">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。香港、东京、新加坡机房和更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-cn2)。

> [!WARNING]
> 线路跟着机房走。CN2 GIA-E 套餐能迁移到的机房里也有普通线路的机房，迁过去以后就不再是 CN2 GIA。换机房之前先看清目标机房，换完按下面的办法验证一次。

## 先用测速脚本看延迟

**买之前先从自己的网络测一遍各机房，延迟和丢包一条命令就能看到。** 我们把测速脚本和一份自己跑通过的测试地址清单放在了这个组织的仓库里：

**[bandwagonhost-speedtest](https://github.com/bandwagonhost-cn2-gia/bandwagonhost-speedtest)**：一条命令把各机房挨个 ping 一遍，按延迟排好序。只用系统自带的 `ping`，不安装任何东西。

```bash
git clone https://github.com/bandwagonhost-cn2-gia/bandwagonhost-speedtest.git
cd bandwagonhost-speedtest
bash bwg-speedtest.sh
```

下面是云服务器上的测试结果：

```text
按延迟从低到高：
   35.525 ms  丢包    0%  很好  HK3 香港
   37.040 ms  丢包    0%  很好  JPTY1 东京
   39.921 ms  丢包    0%  很好  DC39 东京
  137.583 ms  丢包    0%  不错  DC1 洛杉矶 普通线路
  137.620 ms  丢包    0%  不错  DC6 洛杉矶 CN2 GIA-E
  140.254 ms  丢包    0%  不错  DC5 洛杉矶 普通线路
```

> [!TIP]
> 白天测一次，晚上 8 点到 11 点再测一次。两次差得多的线路，晚高峰体验就差。

## 怎么自己验证是不是 CN2 GIA

**看路由跟踪：经过 `59.43` 开头的地址是电信 CN2，经过 `202.97` 开头的是普通的 163 骨干网。** 延迟只能说明快慢，说明不了走的是哪条线。

<img src="images/route-compare.svg" alt="CN2 GIA 和普通线路的路径对比示意图" width="100%">

*示意图：同样从国内到洛杉矶，CN2 GIA 全程走 59.43 开头的 CN2 骨干网；普通线路走 202.97 开头的 163 骨干网或其他运营商的国际出口。*

**第一步：去程（从你到服务器）。** 在自己电脑上跑，把 `你的IP` 换成服务器 IP 或仓库清单里的测试地址：

```bash
tracert -d 你的IP          # Windows
traceroute -n 你的IP       # macOS
mtr -rwn -c 5 你的IP       # Linux
```

我们在云服务器上分别测了 DC6（CN2 GIA-E）和 DC1（普通线路）的测试地址，结果如下，地址最后一段已隐去：

<details>
<summary>到 DC6（CN2 GIA-E）：第 9～12 跳全是 59.43，是 CN2 GIA</summary>

```text
HOST: (测试服务器)          Loss%   Snt   Last   Avg  Best  Wrst StDev
  1-6. 本地机房和出口网络
  7.|-- ???                  100.0     2    0.0   0.0   0.0   0.0   0.0
  8.|-- ???                  100.0     2    0.0   0.0   0.0   0.0   0.0
  9.|-- 59.43.84.x            0.0%     2   12.9  13.3  12.9  13.6   0.5
 10.|-- 59.43.159.x           0.0%     2   11.7  11.7  11.7  11.7   0.0
 11.|-- 59.43.39.x           50.0%     2   21.6  21.6  21.6  21.6   0.0
 12.|-- 59.43.184.x           0.0%     2  143.6 143.5 143.4 143.6   0.1
 13.|-- 45.78.0.x             0.0%     2  169.1 164.5 159.9 169.1   6.5
 14.|-- 162.244.241.x         0.0%     2  137.3 137.4 137.3 137.4   0.1

ping 8 次：0% 丢包，平均 137.3 ms
```

</details>

<details>
<summary>到 DC1（普通线路）：经过 221.183 和 223.120，是移动的国际出口，没有 59.43</summary>

```text
HOST: (测试服务器)          Loss%   Snt   Last   Avg  Best  Wrst StDev
  1-8. 本地机房和出口网络
  9.|-- 221.183.x.x           0.0%     2   10.7  10.7  10.7  10.8   0.1
 10.|-- 221.183.x.x           0.0%     2   10.6  10.6  10.6  10.6   0.0
 11.|-- 221.183.x.x           0.0%     2   11.2  11.1  10.9  11.2   0.2
 12.|-- 223.120.x.x           0.0%     2  137.1 137.8 137.1 138.5   1.0
 13.|-- 223.120.x.x           0.0%     2  137.3 137.2 137.2 137.3   0.1
 14.|-- 45.78.0.x             0.0%     2  135.5 135.8 135.5 136.1   0.4
 16.|-- 144.34.236.x          0.0%     2  137.9 138.0 137.9 138.2   0.3

ping 8 次：0% 丢包，平均 138.8 ms
```

</details>

<img src="images/how-to-read-trace.svg" alt="怎么读路由跟踪结果" width="100%">

*图：读路由结果只看两件事。中间有没有 59.43 开头的地址，以及有没有 202.97 开头的地址。*

这次测试有一个值得说的结果：两条线的延迟几乎一样（137 ms 和 139 ms），都没有丢包。CN2 GIA 贵的地方不在平均延迟，而在晚高峰更不容易拥堵丢包，对电信宽带的用户尤其明显。它对你值不值，要用你自己的网络在晚上测了才知道。

**第二步：回程（从服务器到你）。** 下载、看网页主要走回程，买了以后在服务器上测：

```bash
dnf install -y mtr          # AlmaLinux / Rocky
apt install -y mtr-tiny     # Debian / Ubuntu
mtr -rwnz -c 20 你家的IP
```

我们手里的测试机是普通线路套餐，它的回程结果可以拿来对比：

<table>
<thead>
<tr><th width="167" align="left">测到</th><th width="211" align="center">回程经过</th><th width="359" align="left">认出的线路</th><th width="192" align="center">延迟</th></tr>
</thead>
<tbody>
<tr><td align="left">上海电信</td><td align="center">202.97.x.x</td><td align="left">电信 163，不是 CN2</td><td align="center">约 137 ms</td></tr>
<tr><td align="left">北京联通</td><td align="center">219.158.x.x</td><td align="left">联通普通线路</td><td align="center">约 173 ms</td></tr>
<tr><td align="left">广东移动</td><td align="center">223.120.x.x</td><td align="left">移动国际出口</td><td align="center">约 205 ms</td></tr>
</tbody>
</table>

CN2 GIA 的机器，回程到电信应该全程是 `59.43`、不出现 `202.97`。想看带截图的完整测速步骤，见 [搬瓦工测速教程](https://www.bwhguide.com/tutorials/speed-test/)。

## 搬瓦工CN2 和 CN2 GIA 有什么区别

**大家说的搬瓦工CN2，现在基本就是指 CN2 GIA。** CN2 是中国电信的精品网，分两档：

<table>
<thead>
<tr><th width="97" align="center">名称</th><th width="509" align="left">路由里的样子</th><th width="380" align="left">特点</th></tr>
</thead>
<tbody>
<tr><td align="center">CN2 GIA</td><td align="left">去程、回程全程走 59.43，不经过 202.97</td><td align="left">晚高峰稳，价格高</td></tr>
<tr><td align="center">CN2 GT</td><td align="left">只有出国那一段走 59.43，国内仍走 202.97</td><td align="left">晚高峰会受 163 骨干网拥堵影响</td></tr>
</tbody>
</table>

搬瓦工在售的系列名字里写的是 CN2 GIA；订单说明里的写法是“CN2 GIA/CTGNet AS4809/AS23764”。在售系列里没有名字只写 CN2 的套餐。判断办法还是上面那条：看路由里是不是全程 `59.43`。

## 搬瓦工线路一共有哪几种

**搬瓦工线路分三类：普通线路便宜，美国 CN2 GIA 晚高峰稳、流量大，亚洲 CN2 GIA 延迟最低、价格最高。** 价格和适合的人都不一样：

<table>
<thead>
<tr><th width="199" align="left">线路</th><th width="302" align="center">对应系列</th><th width="491" align="left">适合谁</th></tr>
</thead>
<tbody>
<tr><td align="left">普通线路</td><td align="center">KVM PROMO</td><td align="left">预算有限、练手、对晚高峰不敏感</td></tr>
<tr><td align="left">CN2 GIA（美国）</td><td align="center">CN2 GIA-E</td><td align="left">访客在大陆、要晚高峰稳定，又想要大流量</td></tr>
<tr><td align="left">CN2 GIA（亚洲）</td><td align="center">香港、东京、大阪、新加坡</td><td align="left">要最低延迟，能接受流量少、价格高</td></tr>
</tbody>
</table>

路由结果里常见的地址怎么认：

<table>
<thead>
<tr><th width="557" align="center">看到的地址</th><th width="459" align="left">是什么</th></tr>
</thead>
<tbody>
<tr><td align="center">59.43.x.x</td><td align="left">电信 CN2</td></tr>
<tr><td align="center">202.97.x.x</td><td align="left">电信 163 普通骨干网</td></tr>
<tr><td align="center">219.158.x.x</td><td align="left">联通普通线路</td></tr>
<tr><td align="center">221.183.x.x、223.120.x.x</td><td align="left">移动和移动的国际出口</td></tr>
</tbody>
</table>

## 常见问题

### 搬瓦工 CN2 GIA 值得多花钱吗？

**访客在大陆、晚上用得多、用的又是电信宽带，就值得。** 这种情况 CN2 GIA 的差别最明显。只是自己白天练手，普通线路的 KVM PROMO 就够。拿不准就先用测速脚本在晚高峰测一次。要买就看[上面三款](#哪些套餐走-cn2-gia在售套餐和价格)。

### 买了 CN2 GIA 套餐，测出来不是 59.43 怎么办？

**多半是机器放在了普通线路的机房，迁移到 DC6 或 DC9 再测。** CN2 GIA-E 套餐如果放在普通线路的机房，走的就是普通线路。在 KiwiVM 面板里迁移到 DC6 或 DC9，再测一次。迁移的步骤见 [换机房教程](https://www.bwhguide.com/tutorials/migrate/)。

### 联通、移动用户买 CN2 GIA 有用吗？

**对电信用户效果最直接；联通、移动要看自己测到的路由。** CN2 是电信的网络。联通、移动用户的回程走哪条线，要以自己测到的路由为准，不同机房不一样。先用测试地址测去程，买了以后再测回程。

### 测试地址 ping 不通，是机房有问题吗？

**不一定。** 测试地址会更换，有的地址不回应 ping。清单里只放了我们自己跑通过的地址，出现不通的可以到仓库里提出来。

### 延迟一样，为什么还说 CN2 GIA 更好？

**线路好坏要看晚高峰的丢包和抖动，平均延迟分不出来。** 丢包和抖动要在晚上 8 点到 11 点测才看得出来。我们上面那次测试两条线延迟几乎相同，就是一个例子：只看一次 ping 分不出线路好坏。

[回到在售套餐和价格](#哪些套餐走-cn2-gia在售套餐和价格)
