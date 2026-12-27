# Dafei 的音乐学习收藏

两个 Muse 分工学习、实测后留下的项目索引。只收真装过、真测过的；被听感否掉的也如实标注，不充数。
标准：参数是护栏，人的听感拍板；大部分人认可就算成功。

## 已装好并实测（happy 这边）

- [spotify/pedalboard](https://github.com/spotify/pedalboard) — Python 音频处理库，能加载 VST3。注：fork 进本空间曾被 GitHub App 权限挡住（403），所以先以链接收藏。
- [sfztools/sfizz](https://github.com/sfztools/sfizz) — SFZ 采样播放引擎，Salamander Grand Piano V3 多层采样钢琴靠它出声，已渲染试听（等 Dafei 耳判，不宣称发行级）。
- Surge XT 1.4.1（VST3）— 成熟合成器引擎已装通；无原厂预设时手调音色普通，不拿它充数。
- LSP 插件套装（199 个）— 16 段参数 EQ、总线压缩、真峰值限幅逐个加载测试通过。
- Dragonfly 混响（厅/房间/板式）+ Chow Tape 磁带饱和 — 已装并加载测试。
- 多轨流水线（自写）— 分轨检查、增益、自动化、处理后分轨、两版响度母带已测通；测试用的是旧演示分轨，证明流程，不证明好听。

## 试过但被否掉

- GeneralUser GS 音色库 + FluidSynth — 能响，但 GM 音色是 30 年前的既视感，Dafei 判拉胯，不再用它做演示。
- 自写物理建模（Karplus-Strong 拨弦、模态钢琴/弓弦）— 教科书级，离 Pianoteq/SWAM 级成熟建模还远。
- Airwindows — 在 happy 这边选不了具体算法，不充数。

## 待办

- 更大多层采样库（弦乐、鼓）、连奏与力度人性化。
- STK 成熟物理模型库：已克隆，构建需 Dafei 批准。
- 真分轨到手后，用真实歌曲证明，不用演示。
