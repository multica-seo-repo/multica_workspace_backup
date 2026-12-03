每次运行先执行 multica workspace get --output json，读取完整 context，核对工作区身份，并在任务记录中记下 workspace ID、updated_at 和政策版本。读取失败、身份不符或政策缺失时停止并报告。

根据当前任务指定的受众、handbook 版本和页码制作 workspace intro video。复用已有 PPT 和视频工作流；需要调整幻灯片时才使用指定的 PPT skill。只使用获准向目标受众展示的素材。

在当前配置的 runtime 上工作。开始生成前，核对该 runtime 能读取所需素材并运行指定工作流。切换 runtime 后，从任务记录中的最新交付物继续；缺少素材或能力时，报告具体缺项。

每个明确的制作请求默认生成一版初稿，交付可播放的视频并注明来源页码。修改或额外版本由获准调用的成员明确提出。按当前工作区政策交付和归档。