幻灯片1：封面
- 标题：完全开源 GPU 资源管理技术概览
- 副标题：技术选型与实现要点（精简）
- 日期：2026-08-27

备注：封面可放大标题、居中，副标题小一号。

---

幻灯片2：议程
- 1) 目标与约束
- 2) 关键能力一览
- 3) 推荐云原生技术栈（组件简介）
- 4) 推荐 HPC 技术栈
- 5) 功能对比表
- 6) PoC 最小可行集
- 7) 项目链接（附录）

备注：简短列点，便于进入技术细节。

---

幻灯片3：目标与约束
- 目标：构建可商用、完全开源、无厂商闭源依赖的 GPU 资源管理平台。
- 约束：不引入厂商专有 vGPU；硬件驱动（GPU 驱动）为硬件厂商提供但不属于平台闭源部分。

备注：强调“完全开源”的定义与硬件层面不可避免的驱动依赖。

---

幻灯片4：关键能力一览
- GPU 统一纳管与池化（节点与设备管理、device-plugin）
- GPU 虚拟化/分区（说明：开源层面无通用 vGPU，MIG 为硬件特性）
- 监控与告警（Prometheus + Grafana + dcgm-exporter）
- 作业/批处理调度（Volcano / Slurm / Kubeflow）
- 多租户隔离（Kubernetes namespace / Slurm partition）
- 计量与成本分析（OpenCost / Kubecost / SlurmDB）
- 服务目录（KubeSphere / Open OnDemand / Kubeflow Pipelines）

备注：针对每项能力给出简短说明。

---

幻灯片5：推荐云原生技术栈（一句话说明）
- Kubernetes：容器编排与资源调度基础
- Volcano：K8s 上的批作业/高级调度器（gang scheduling）
- Kubeflow：ML 工作流与任务编排
- KubeSphere：多租户控制台与项目管理（UI）
- Prometheus + Grafana：监控与可视化
- OpenCost / Kubecost：成本计量与分摊

备注：每项一行，便于观众快速理解组件职责。

---

幻灯片6：推荐 HPC 技术栈（一句话说明）
- Slurm：成熟的 HPC 作业调度与计费（SlurmDB）
- Open OnDemand：用户门户与服务目录（交互式应用）
- Prometheus + Grafana：集群监控

备注：适用于大批量批处理与科研场景。

---

幻灯片7：功能对比表（精简）
- 列：项目 | 许可 | GPU 分配 | 监控 | 调度 | 多租户 | 计量 | 服务目录
- 行：Kubernetes + Volcano | Apache-2.0 | 是 | 是 | 是 | 是 | OpenCost | 部分（KubeSphere）
- 行：Kubeflow | Apache-2.0 | 是 | 是 | 是 | 是 | 集成 | Pipelines
- 行：KubeSphere | Apache-2.0 | 是 | 是 | 是 | 是 | 集成 | 是
- 行：Slurm | GPLv2 | 是 | 集成 | 是 | 是 | SlurmDB | 部分(Open OnDemand)

备注：表格在 PPT 中以简洁表格展示并在备注中说明 GPLv2 的合规注意点。

---

幻灯片8：PoC 最小可行集（云原生示例）
- 目标：在 1 个 K8s 集群上演示按 namespace 的 GPU 作业调度与成本计量
- 最小组件：Kubernetes（1 master + 2 worker, 至少 1 GPU node）
  - Volcano（调度）
  - KubeSphere（UI / 多租户）
  - NVIDIA k8s-device-plugin（设备接入）
  - dcgm-exporter + Prometheus + Grafana（监控）
  - OpenCost（成本计量）
- 验证点：不同 namespace 提交 GPU 作业、监控指标采集、按 namespace 产生成本报表

备注：给出高层部署步骤与验收准则。

---

幻灯片9：项目链接（附录）
- Kubernetes: https://github.com/kubernetes/kubernetes
- Volcano: https://github.com/volcano-sh/volcano
- Kubeflow: https://github.com/kubeflow/kubeflow
- KubeSphere: https://github.com/kubesphere/kubesphere
- Prometheus: https://github.com/prometheus/prometheus
- Grafana: https://github.com/grafana/grafana
- OpenCost: https://github.com/opencost/opencost
- Kubecost (cost-model): https://github.com/kubecost/cost-model
- Slurm: https://github.com/SchedMD/slurm
- Open OnDemand: https://github.com/OSC/ondemand
- NVIDIA k8s-device-plugin: https://github.com/NVIDIA/k8s-device-plugin
- NVIDIA dcgm-exporter: https://github.com/NVIDIA/dcgm-exporter

备注：在 PPT 中可将每行链接设置为超链接。

---

幻灯片10：结束与关键提示
- 关键提示：完全开源方案无法在软件层面提供通用 vGPU；需要评估硬件（MIG）或考虑厂商方案（有闭源风险）
- 下一步建议：根据目标负载选定云原生或 HPC 路线并做小规模 PoC

备注：结尾强调限制与下一步建议。
