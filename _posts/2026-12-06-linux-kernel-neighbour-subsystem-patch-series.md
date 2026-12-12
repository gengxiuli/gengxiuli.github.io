---
layout: post
title:  "linux kernel neighbour subsystem patch series"
date:   2026-12-12
category: linux
tags:   linux kernel neighbour
---

## neighbour邻居子系统支持netns隔离

<https://lore.kernel.org/all/20260902203722.926528-kuniyu@google.com/>

上面这个链接里有neigh子系统修改成ns的所有15个patch的链接地址，以及一些参考链接

<https://lore.kernel.org/all/20260902203722.926528-1-kuniyu@google.com/>

第一个patch有对后续所有patch的说明。

16 partial matches found:

<https://lore.kernel.org/all/20260902203722.926528-1-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-2-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-3-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-4-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-5-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-6-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-7-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-8-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-9-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-10-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-11-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-12-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-15-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-14-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-13-kuniyu@google.com/>
<https://lore.kernel.org/all/20260902203722.926528-16-kuniyu@google.com/>

<https://lore.kernel.org/netdev/20260902143023.GA3966681@shredder/>

对于上述15个patch合入后的一些补充说明



<https://lore.kernel.org/netdev/20260930200326.718459-1-kuniyu@google.com/>

上面这个链接是一些补充修改

9 partial matches found:

<https://lore.kernel.org/netdev/20260930200326.718459-1-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-2-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-3-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-4-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-5-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-6-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-7-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-9-kuniyu@google.com/>
<https://lore.kernel.org/netdev/20260930200326.718459-8-kuniyu@google.com/>



<https://lore.kernel.org/all/20261003212336.1304988-1-kuniyu@google.com/>

上面这个链接是把ipv4/ipv6的lookup/create函数彻底分开的一些说明

10 partial matches found:

<https://lore.kernel.org/all/20261003212336.1304988-1-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-2-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-3-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-4-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-5-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-6-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-7-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-8-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-9-kuniyu@google.com/>
<https://lore.kernel.org/all/20261003212336.1304988-10-kuniyu@google.com/>

上面这个问题早在2018年就有人提交过patch，但是没有合入主线。

<https://lore.kernel.org/netdev/20180717120651.15748-1-dsahern@kernel.org/>