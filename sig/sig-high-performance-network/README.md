***注意：本文档所有的斜体内容，请在完成时删除***

# SIG名称

用描述新申请SIG计划工作的范围和目标，包括但不限于：

- Sig-high-performance-network的必要性
- 1. 网络加速技术：DPDK/RDMA/XDP/EVS独立于内核协议栈，为上层应用提供了更优于内核协议栈的网络协议栈服务。当前这几类网络加速技术已经被广泛使用在各种应用场景。
  2. UMDK(Unified coMmunication Development Kit)是一套面向灵衢超节点和集群的高性能**统一互联**通信库，旨在以灵衢互联协议为中心构建计算原生网络，为**AI训推**提供**超节点通信加速**能力。它包含**URMA(统一远程内存访问)**、**CAM(超节点通信加速库)**、**URPC(统一远程过程调用)**、**ULOCK(统一分布式锁)**、**USOCK(统一Socket通信)**等组件，可提升**AI训推**、HPC、大数据、数据库及典型中间件的通信性能。
  3. 为了让使用openEuler的厂商、爱好者能够更方便、更准确的使用网络加速技术，openEuler应该维护、开发、优化这几类网络加速技术相关的基础软件包、驱动、语言库软件包、工具软件包、基础服务软件包、应用软件包等。
  4. 通过本sig的持续发展，实现openEuler特色的网络加速技术体系，体现几个特点：易用性、高性能、更好的软件生态。
- Sig-high-performance-network的业务范围
- 1. 维护DPDK/RDMA/XDP相关软件包，包括
  2. - 基础软件包：RDMA-Core、DPDK、DPDK驱动。 
     - 语言库：dpdk-go、libbpf、goebf等
     - 工具包：dpdk-perf、xdp-tools、dpdk-benchmark等
     - 基础服务：libnet、libvma、libkefir等
     - 应用软件包：cilium、lvs-fnat-xdp、kantran、eVS等
  3. 开发openEuler高性能网络服务，包括通用用户态协议栈、高性能LVS、高性能eVS转发等。
  4. 跟踪热点技术相关的应用发展，包括的方向有：XDP改造内核网络基础设施、XDP改造容器/虚拟化网络、DPDK性能优化等几个方向。

# 愿景

请[查看](./Vision.md)

Please [readme](./Vision-en.md)

# 组织会议

- 公开的会议时间：北京时间，双周周四晚上，19:00~20:00



# 成员

*<必选，请在此给出团队成员的列表>*

### Maintainer列表

- luzhihao@huawei.com
- huangliming5@huawei.com
- wuchangye@huawei.com
- liuxin264@huawei.com
- liyangyang20@huawei.com
- jerry.lilijun@huawei.com
- liangchangwei@kylinos.cn
- wangfeifei40@huawei.com

### Committer列表

- 蒋 恒[@jiangheng12](https://gitee.com/jiangheng12) email: jiangheng14@huawei.com
- 李辉松[@li-huisong](https://gitee.com/li-huisong) email: lihuisong@huawei.com
- xiesongyang[@supercharge](https://gitee.com/supercharge) email: xiesongyang@huawei.com
- 朱俊豪[@compile_success](https://gitee.com/compile_success) email: zhujunhao11@huawei.com
- 万峰[@kywanfeng](https://gitee.com/kywanfeng) email: wanfeng@kylinos.cn
- 张孟玄[@mengxuanzhang](https://gitee.com/mengxuanzhang) email: zhangmengxuan@kylinos.cn
- 胡义臻[@xiangyu2020](https://gitee.com/xiangyu2020) email: huyizhen2024@163.com
- 田鑫[@OGman](https://gitee.com/OGman) email: tianx@yunsilicon.com
- 钱荣[@martinshare](https://gitee.com/martinshare) email: qianrong@yunsilicon.com
- 黄炳康[@huang_bing_kang](https://gitcode.com/huang_bing_kang) email: 1209365920@qq.com
- 丁璇[@xuan_ding](https://gitcode.com/xuan_ding) email: ahudxuan@163.com
- 李杰[@lijie_printk](https://gitcode.com/lijie_printk) email: 1304877502@qq.com

#### UMDK 项目 Committer 列表
- qianguoxin[@qianguoxin](https://gitee.com/qianguoxin) email: qianguoxin@huawei.com
- Yan Fangfang[@fangfang-yan](https://gitee.com/fangfang-yan) email: fangfang.yan@huawei.com

#### RDMA-Core项目Committer列表
- 汤乘畅[@hellotcc](https://gitee.com/hellotcc) email: tangchengchang@huawei.com
- 黄俊贤[@hginjgerx](https://gitee.com/hginjgerx) email: huangjunxian6@hisilicon.com

### 突出贡献者
| gitee昵称 | giteeID | 邮箱 | 姓名(可选)|
|---|---|---|---|
|yyang|yyangoO|yyangoo@outlook.com|杨洋|
|honggangli|honggangli22|honggangli@163.com|黎红刚|

# 联系方式

- 邮件列表 <high-performance-network@openeuler.org> <dev@openeuler.org>  
  [注册邮件列表](https://mailweb.openeuler.org/postorius/lists/high-performance-network.openeuler.org/) [历史邮件](https://mailweb.openeuler.org/hyperkitty/list/high-performance-network@openeuler.org/)
- [IRC公开会议]()
- 视频会议
- 微信  
 ![wechat_QR](./sig-wechat-qr.jpg)



# 项目清单

repository地址：

- https://gitee.com/src-openeuler/dpdk
- https://gitee.com/src-openeuler/rdma-core
- https://gitee.com/src-openeuler/libvma
- https://gitee.com/src-openeuler/polycube
- https://gitee.com/src-openeuler/cilium
- https://gitee.com/src-openeuler/katran
- https://gitee.com/src-openeuler/pistache
- https://gitee.com/src-openeuler/libyang
- https://gitee.com/src-openeuler/libtins
- https://gitee.com/src-openeuler/go-bindata
- https://gitee.com/src-openeuler/seastar
- https://gitee.com/src-openeuler/gazelle-cni
- https://gitee.com/openeuler/evs
- https://gitee.com/openeuler/gazelle-cni
- https://gitee.com/src-openeuler/gazelle
- https://gitee.com/openeuler/gazelle
- https://gitee.com/src-openeuler/oncn-bwm
- https://gitee.com/openeuler/oncn-bwm
- https://gitee.com/openeuler/GNFC
- https://gitee.com/openeuler/Replay-N

