# 7812 恒流源 Rev B

PCB 尺寸为 100 × 100 mm。元件全部为直插。打板上传同目录的
Gerber_CC7812_RevB_100x100.zip，使用普通双层 FR-4、1.6 mm 板厚、1 oz 铜厚和单板铣边。
默认将 J3 短接在 2–3，电流流经板载 15 Ω 电阻。外接方式将同一只短接帽换到 1–2。
J1 接板外隔离变压器的 20 VAC 副边。220 VAC 市电只到成品隔离电源的输入端。

嘉立创 EDA 专业版使用 CC7812_RevB_嘉立创工程.epro2，通过「文件 → 导入 → 嘉立创 EDA（专业版）」导入。
KiCad 8 工程在 KiCad/。同时包含原理图、PCB、项目和本地库。
如果需要从 KiCad 重新转换，使用 CC7812_RevB_for_EasyEDA.zip，其中元件符号和封装已嵌入工程。
Gerber 由同一份通过检查的 KiCad 工程导出。换版前核对修订号和生产文件。

SPICE 中的 .cir 网表可在 ngspice 中运行。名义工况用 nominal.cir，
条件和结果在 conditions_and_metrics.csv。模型用于整流、纹波、压差和耗散估算。
实物电流精度和温升依所用器件与安装状态确认。

Verification/ 含原始 DRC、ERC、网络与导出文件的检查记录。
有原生嘉立创工程时，easyeda_comparison.json 记录其中的走线、钻孔和焊盘网络与 KiCad 设计的对照结果。
生产 ZIP 的 SHA-256 在 manufacturing_checks.json 中。
