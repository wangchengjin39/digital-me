# Jensen Wang

先进封装热设计与热力耦合仿真 · 电子设备散热与 CFD · 焊接传热与 Python 仿真数据分析

[AI 可读简介](./START.md)　/　[JSON](./profile.json)

## 三个传热问题

### 焊速怎样改变测点的温度历程？

用 Ansys Mechanical 和 Python 比较两种焊速下的温度历程。在相同功率和路径下，仿真中较慢的热源让测点峰温更高、出现更晚。

[移动高斯热源下的板材导热 →](https://github.com/wangchengjin39/moving-gaussian-heat-transfer)

### 同一款风扇下，鳍片越多越好吗？

用 Fluent 比较 9 片与 18 片鳍片。固定流量时，18 片方案的峰温更低。引入同款风扇的性能曲线后，9 片方案获得更大风量，峰温反而更低。

[200 W 风冷散热器方案对比 →](https://github.com/wangchengjin39/heatsink-cfd-comparison)

### 峰温降低后，还能准确判断热点在哪吗？

考察降低峰温对热点定位的影响。增强均热后，原测点更难区分两个发热位置。在假定 ±0.10 ℃ 测温误差的仿真中，调整测点和阈值后可重新区分。

[均热设计对热点定位的影响 →](https://github.com/wangchengjin39/heat-spreader-hotspot-study)
