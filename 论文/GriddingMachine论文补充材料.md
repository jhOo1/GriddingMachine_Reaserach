# GriddingMachine论文补充材料

## S1 从目录更新到模式参数组织的Julia示例

以下示例对应正文第2.3、2.4节，依次完成数据目录配置与更新、ELEV数据集完整性下载、US-NR1附近格点读取和2020年第二套陆面参数集合（`gm2`）的参数组织。`gm2`由14类土壤、冠层、叶片、地形、陆地掩膜和植物功能型标准化数据集组成。

| 数据操作 | 调用方法 | 主要作用或返回结果 |
|---|---|---|
| 配置数据环境 | `Collector.configure!` | 指定本地数据根目录和数据库文件来源 |
| 更新数据库文件 | `Collector.update_database!` | 检查新目录的结构和字段，更新本地文件及内存中的目录 |
| 获取标准文件 | `Collector.download_dataset!` | 返回本地文件路径。启用严格校验时，目录须同时登记文件大小和SHA-256摘要 |
| 读取单个数据集 | `Indexer.read_dataset` | 按路径或标签读取全域网格、指定周期的切片或格点数据 |
| 读取陆面参数 | `Requestor.grid_dict` | 按集合名称、年份和位置返回格点陆面参数字典 |
| 读取气象驱动 | `Requestor.grid_weather` | 返回格点逐小时气象序列及相应的时间轴 |

真实气象案例在US-NR1读取2020年8类ERA5标准化数据集。八文件共12 575 376 138字节，各字段包含8784个逐小时值；`grid_weather`与`NetcdfIO.read_nc`底层读取的最大绝对差均为0，FDOY与按输入站点经度计算时间偏移的独立公式逐点一致。真实陆面参数和气象驱动共同通过Emerald初始化及60 s首步。单位审计确认PPT按米水层解释；修订文件以V1_R1物理文件发布到机构FTP，原V1保留，正式目录的V1逻辑标签指向R1。FTP回下载和全新Collector获取均通过SIZE/SHA-256与结构核验。逐文件SHA-256、值域和环境见`experiment_data/03_09/real_era5_result.toml`及`论文/experiments/03_09_ERA5真实气象链路实验结果.md`。代码版本与实验记录见S8。

```julia
using GriddingMachine
using GriddingMachine.Collector
using GriddingMachine.Indexer
using GriddingMachine.Requestor

Collector.configure!(home = joinpath(homedir(), "GriddingMachine"))
Collector.update_database!()

file = Collector.download_dataset!(
    "ELEV_4X_1Y_V1"; require_integrity = true
)
elevation = Indexer.read_dataset(file, 40.0329, -105.5464)
parameters = Requestor.grid_dict("gm2", 2020, 40.0329, -105.5464)
```

上述严格校验示例使用同时登记了文件大小和SHA-256摘要的目录条目。使用时应先确认所用目录版本中该条目的登记情况。目录和标准化数据集也可来自完成归档与完整性核验的研究材料。此时通过`catalog_file`和数据根目录指定相应副本，后续读取及模式参数组织保持相同接口。

### S1.1 气象时间轴与降水量纲

气象接口按年度逐小时序列构建模式时间轴。第k个小时的索引从1开始，按接口的小时中点约定和经度λ（东经为正，单位为度）计算`FDOY = (k − 0.5 + λ/15) / 24`。零点对应所选年度UTC的起始时刻，λ/15为地方平太阳时相对UTC的小时偏移；该约定用于构建模式时间轴，不改变源文件的气象变量值。经纬度调用采用请求位置的经度，数组索引调用采用规则格点中心经度。Emerald以FDOY计算太阳天顶角，使气象序列与模式的日内辐射计算对应。US-NR1请求经度为−105.5464°，偏移为−7.0364267 h，2020年的8784个小时依次保持连续编号。实现分别见GriddingMachine.jl的`src/Indexer/grid-weather.jl`和Emerald的`src/Land/simulation/5-prescribe.jl`。

ERA5逐小时总降水按每小时累计的米制水层解释，依据为正文文献[8]所列ERA5 reanalysis hourly data定义。标准NetCDF降水的原始数值保持不变，单位属性由`mm`修订为`m`；年度累计0.496409 m等于496.409 mm，作为数值尺度和量纲的核对结果。Emerald采用`q = P × ρ / (M × Δt)`将其转为摩尔通量，其中P为小时累计水层厚度（m），ρ为水密度（kg m⁻³），M为水的摩尔质量（kg mol⁻¹），Δt为3600 s，q的单位为mol m⁻² s⁻¹。

### S1.2 光合参数换算与单位

叶片羧化与电子传递能力的关联参见正文文献[5]。具体参数组织采用所用GriddingMachine模式输入实现的固定比例：`JMAX25 = 1.73 × VCMAX25`，`B6F = 0.0089 × VCMAX25`。其中VCMAX25和JMAX25分别表示25 ℃下最大羧化速率和最大电子传递速率，单位为μmol m⁻² s⁻¹；B6F表示细胞色素b6f复合体含量，单位为μmol m⁻²。0.0089为该速率到含量换算所采用的比例系数，其时间量纲为s。固定比例来源于GriddingMachine.jl的`src/Indexer/grid-dict.jl`，参数单位对应Emerald的`src/Namespace/plant/leaf/photosynthesis.jl`定义。这些关系用于本文的模式参数组织，文献[5]提供生理关联背景，具体比例由上述实现规定。

### S1.3 ERA5文件与输入字段记录

本文2020年ERA5案例采用8类文件，合计12 575 376 138字节，各主变量的形状均为360×180×8784。站点序列由FDOY和地表气压、降水、漫射与直射短波辐射、长波辐射、气温、水汽压亏缺及风速组成，共9个输入字段；Emerald适配后形成16个模式驱动字段。逐文件大小、SHA-256、变量单位和值域，以及模式字段记录保存在`experiment_data/03_09/real_era5_result.toml`和`论文/experiments/03_09_ERA5真实气象链路实验结果.md`。

### S1.4 不同植被覆盖条件下的读取结果

US-NR1站点和撒哈拉格点的读取记录见`论文/experiments/03_04_data/land_grid_candidate_pilot.toml`。在撒哈拉格点，陆地掩膜为1，叶面积指数为缺失值，经纬度接口据此判定该格点无植被，记录为`grid_dict_success = false`、`grid_dict_key_count = 0`。在预先提供参数的合成数据测试中，程序还可单独处理裸土条件。两种调用所用的输入不同，合成数据测试的结果不能作为该撒哈拉格点的返回值。相关实现及示例见GriddingMachine.jl的`src/Indexer/grid-dict.jl`和`test/jhao/model-inputs.jl`。

## S2 Collector目录维护接口

Collector在单标签获取之外提供目录更新、全库同步、历史数据整理、目录树和数据集信息查询。`sync_database!`在更新目录后遍历有效标签并复用事务式下载逻辑；历史数据整理依据当前有效目录识别版本状态；路径、URL、完整性元数据和本地文件状态通过统一查询接口呈现。目录更新、同步和数据获取共享schema校验和临时文件落盘逻辑；当目录条目提供`SIZE`与`SHA256`时，可启用严格完整性核验。历史兼容条目若缺少这些字段，不计入本文严格完整性结论。

### S2.1 标签、目录字段与更新过程

标签基本形式为`TAG_(PREFIX_)NX_MT_(YYYY_)VV(_REVISION)`，表达类别、可选前缀、空间与时间分辨率、可选年份、数据版本及可选修订号。目录条目以标签为键，字段包括安全相对路径`PATH`、一个或多个下载地址`URL`，以及可选文件字节数`SIZE`和摘要`SHA256`。目录生成器根据待发布NetCDF及公开地址生成相对路径和去重地址列表；对新登记或严格管理的条目计算字节数与SHA-256。

远端目录先下载到临时路径，经根节点和字段规范校验后替换本地正式目录，并保留上一有效版本。各镜像尝试使用进程级唯一临时文件；内容核验通过后才进入正式路径，失败尝试与既有有效文件相互隔离。全库同步、状态查询和历史数据整理复用相同目录与获取逻辑。

### S2.2 目录管理评价操作

目录管理评价采用不同版本的Artifacts.yaml、多个NetCDF文件与两个镜像端点，覆盖目录首次建立与更新、单数据集获取、全库同步、历史整理和状态查询。重复调用的获取结果、文件摘要及缓存状态与小型参考目录的预设结果比较；对应的镜像与缓存状态矩阵见S6，完整操作和原始文件记录随研究材料归档。

## S3 配置与贡献材料

YAML以`SCHEMA_VERSION`标明配置规范版本，`FILE`描述文件命名及批量组合，`FOLDER`指定原始数据和输出目录，`DATA`及可选`STD`描述源变量与处理规则，`GRIDDINGMACHINE`记录数据标签和可选修订号。`DIMENSIONS`明确每个源变量的维度顺序；坐标方向、缩放、有效范围和`GAPFILL`缺失值策略均由相应字段表达。配置校验在执行前检查字段类型、必需项、数值范围、互斥关系及批量参数长度。字段说明和贡献步骤见GriddingMachineDatasets的配置规范及贡献指南。

以下为本文OISST案例实际使用的完整配置，对应`experiment_data/03_08/oisst_20220225.yaml`。源适配器已提取单例时间与垂向维度并解码存储值，配置进一步声明源维度、经度变换、有效范围和原值保持策略。

```yaml
SCHEMA_VERSION: 1
GRIDDINGMACHINE:
  TAG: "SST_OISST"
DATA:
  LABEL:
    - "sst_source"
  UNIT: "degree_Celsius"
  CHANGE_LOGS:
    - "The only time and zlev layers were extracted by the versioned OISST source adapter."
    - "Packed source values were decoded using the source scale_factor and add_offset."
    - "Source fill values were represented as NaN."
    - "Source identity: oisst-avhrr-v02r01.20220225.nc; SHA-256: b5e91dacb3ed85819b47b516dd4edb7dab7fb6ae7bf67062cef03cd0333c9b73."
  VERIFY_ONCE: false
  LIMITS:
    - -3.0
    - 45.0
  ABOUT: "NOAA/NCEI OISST v2.1 daily sea surface temperature for 2022-02-25."
  GAPFILL: "KEEP_AS_IS"
  DIMENSIONS:
    sst_source:
      - "lon"
      - "lat"
  FLIP_LON: true
FILE:
  PATTERN: "PREFIX_NX_X_MT_YYYY_VV.nc"
  PREFIX:
    - "OISST"
  YYYY:
    - 20220225
  VV:
    - "V1"
  NX:
    - 4
  MT:
    - "1D"
FOLDER:
  ORIGINAL: "oisst"
  REPROCESSED: "oisst"
```

本地交互式配置生成器提供表单化输入、YAML预览与保存功能。界面提交的结构化参数由`YamlBuilder`转换为配置对象，并使用与`process_dataset!`相同的schema完成字段解析。交互界面与程序化构建方式由此生成结构一致、可直接进入标准化数据生产流水线的YAML配置。

### S3.1 缺失值策略及生产检查

`GAPFILL`支持数值常数、`MEAN`、`KEEP_AS_IS`、`INT_NAN_TO_1`、`NO_LAND_NAN`和`NO_NAN`。数值常数和`MEAN`分别以给定值或分层`nanmean`填补陆地区域缺失值；`KEEP_AS_IS`保持数组中的缺失状态；`INT_NAN_TO_1`将缺失值补为1并对数组整数化；后两项分别检查陆地区域和全域是否仍有缺失值。策略应与变量的物理含义及区域适用性相符。高程填补配置采用常数0，ELEV重复处理实验则采用`KEEP_AS_IS`，且不执行缩放和范围裁剪，二者用于不同处理目的。

生产流程读取主变量与可选不确定性变量后转换为`Float32`，再按配置重排维度、调整坐标、缩放、过滤有效范围并处理缺失值。标准支持分辨率的陆地完整性检查使用重采样的`LM_4X_1Y_V1`掩膜，其他分辨率采用对应专用规则。`VERIFY_ONCE`记录同一配置组合的首次空间方向确认；方向图与自动结构检查共同核对数据和坐标的对应关系。

## S4 标准化数据生产操作矩阵

标准化数据生产评价由31个编号实例组成，其中29个为自动实例，空间方向测试 V01（方向正确）和 V02（南北反转）用于人工检查。自动实例在Windows、macOS和Linux持续集成环境中运行，人工实例分别呈现方向正确和南北反转的非对称位置编码图。

**表S1 网格数据标准化的31组检查实例**

| 处理环节 | 实例数 | 数据或操作 | 核对内容 |
|---|---:|---|---|
| D 维度顺序 | 5 | 二维和三维数组的标准顺序、维度重排及不支持的维度组合 | 维度名称、数组形状、格点位置及错误提示 |
| C 坐标排列 | 4 | 纬度翻转、经度翻转、0°～360°经度重排及组合变换 | 坐标方向与各格点数值的对应关系 |
| N 数值处理 | 4 | 单精度输出、线性换算、有效范围检查及原值保留 | 数值误差、范围端点和缺失值分布 |
| G 缺失值处理 | 8 | 常数或分层均值填补、保留缺失值、陆地与全域检查、整数化及未知策略检查 | 填补位置与数值、缺失值记录及异常处理 |
| Y 配置文件 | 4 | 最小配置、必填字段缺失、配置生成及数组长度不匹配 | 配置能否执行、错误字段定位及文件生成情况 |
| O 文件输出 | 4 | 主变量`data`、不确定性变量`std`、已有文件和重复标签 | 变量形状与属性、已有文件保护及标签唯一性 |
| V 人工判图 | 2 | 南北方向正确和反转的空间分布图 | 图中数值分布与已知地理位置是否相符 |

自动实例使用确定性位置编码数组，使维度交换、坐标变换和数值处理后的目标值均可直接计算。完整原始记录位于`论文/experiments/03_01_data`，实验设计和结果说明分别位于`论文/experiments/03_01_数据生产正确性测试协议.md`和`论文/experiments/03_01_Windows合成矩阵结果.md`。

### S4.1 OISST登记与下载记录

连续3次生成的OISST标准文件均为997 006字节，数据值、坐标和SHA-256保持一致。目录登记与回环HTTP获取通过字节数和SHA-256核验，下载后未遗留临时文件；统一读取结果与独立参考逐点一致。完整记录见`论文/experiments/03_08_真实异构OISST端到端结果.md`及`experiment_data/03_08`。

## S5 跨操作系统运行一致性与应用证据矩阵

证据由固定依赖下的持续集成、本地独立环境观测以及真实网络与数据应用三个层次组成。持续集成用于检查确定性核心代码路径在Windows、macOS和Linux上的运行一致性；性能、真实网络和真实数据案例按各自环境单独记录，不将环境依赖结果等同于广义科学可复现性。

**表S2 不同运行环境下的数据处理、获取与模式输入验证**

| 验证内容 | 运行环境 | 数据与方法 | 主要结果或核对项目 |
|---|---|---|---|
| 核心功能 | Windows、macOS、Linux | GriddingMachine核心功能测试 | 各系统均通过63项测试 |
| 数据标准化 | Windows、macOS、Linux | 配置检查及数据处理程序集成测试 | 各系统均通过38项配置测试和35项集成测试 |
| 数据处理与分发 | Windows、macOS、Linux | 受控数据转换、文件分发及镜像访问 | 各系统完成29组自动检查、40次分发测量和65次镜像状态检查 |
| 模式接口 | Windows、macOS、Linux | 以相同的合成数据驱动Emerald | 各系统均通过5项模式状态检查 |
| 首次读取与镜像切换 | Windows、macOS | ELEV和LAI的两种分发方式及13种镜像访问情形 | 首次读取用时、文件摘要、原有文件及临时文件状态 |
| 网络访问 | 中科大校内网和两个校外网络 | 从机构FTP和Zenodo获取4个数据集 | 按访问条件统计成功次数，核对文件大小及SHA-256摘要（表S4） |
| 其中，校内双镜像对照 | 中科大校内网 | 每个数据集分别从两个地址各下载3次 | 24次下载均通过校验，比较同一文件的下载用时 |
| 模式应用 | US-NR1站点 | 14类陆面数据和8类ERA5气象驱动 | 核对34个陆面参数字段和全年8784个逐小时时刻，检查Emerald初始化及首个时间步（60 s）的状态 |

各操作系统的依赖版本、持续集成记录和原始输出随研究材料归档。镜像访问条件及下载结果见S6。

### S5.1 多语言数据自动下载

Matlab、Octave、Python、R、C和Fortran接口均支持文件URL和数据标签下载。各接口通过同一Python程序解析本地Artifacts.yaml、尝试目录中的候选镜像，并在提供文件大小或SHA-256信息时核验内容。表中列出当前接口的调用方法。url、tag、output、catalog、byte_count和digest分别表示下载地址、数据标签、本地输出路径、数据库文件路径、文件字节数和SHA-256摘要。Matlab、Octave和R示例中的catalog_path同样指数据库文件路径。

| 语言 | 按网址下载并指定文件大小和摘要 | 按标签下载并读取本地目录 |
|---|---|---|
| Matlab / Octave | `gm_download(url, output, 'Size', byte_count, 'SHA256', digest)` | `gm_download('', output, 'Tag', tag, 'Catalog', catalog_path)` |
| Python | `gm_download(url, output, size=byte_count, sha256=digest)` | `gm_download(output=output, tag=tag, catalog=catalog)` |
| R | `gm_download(url, output, size = byte_count, sha256 = digest)` | `gm_download(output = output, tag = tag, catalog = catalog_path)` |
| C | `gm_download_checked(url, output, NULL, NULL, size_text, digest)` | `gm_download_tag(tag, catalog, output)` |
| Fortran | `gm_download(output, url=url, size=byte_count, sha256=digest)` | `gm_download(output, tag=tag, catalog=catalog)` |

文件URL调用中的大小和摘要参数可按所需核验信息提供；标签调用使用目录登记的完整性信息。Python程序通过`from clients.download import gm_download`导入下载函数。C程序包含头文件`gm_download.h`，其中size_text为十进制字节数字符串。Fortran程序先编译`clients/gm_download.f90`，再通过`use gm_client, only: gm_download`导入函数，字节数采用64位整数。C和Fortran接口的返回值为0时表示成功。可运行的示例见`test/clients`，安装方法见`clients/README.md`。

独立运行记录覆盖原有URL调用、文件大小与摘要核验、标签下载及首镜像不可用时的回退、错误SHA-256、错误目录文件大小和指定下载脚本六类情形。成功下载的二进制内容、字节数和摘要与参考文件一致；错误完整性信息得到明确返回，原文件保持不变且无临时文件残留。运行采用与源码不同的工作目录，路径包含空格和特殊字符；Linux案例还包含中文文件名。

Python的13项回归用例在Linux和Windows完成；C、Fortran和R在两类环境分别完成六项接口用例，Octave在Linux完成六项。Matlab使用R2025b Update 7的真实会话独立完成六项调用。详细版本、逐项结果及云端日志见`clients/VALIDATION.md`、跨语言运行记录https://github.com/CliMA/GriddingMachine.jl/actions/runs/38398605480与Matlab运行记录https://github.com/CliMA/GriddingMachine.jl/actions/runs/38398605598。

## S6 多镜像获取与实际网络访问

### S6.1 受控场景

多镜像获取评价由13个受控状态场景组成，覆盖候选排序、地址遍历、缓存复用、内容完整性和正式文件状态。每个场景在Windows和macOS独立环境中重复5次，候选顺序、获取结果、SHA-256、临时文件回收和正式文件状态构成统一记录。

**表S3 13种镜像访问情形下的文件获取与完整性检查**

| 编号 | 预设情形 | 预期处理结果 |
|---|---|---|
| M01 | 两个镜像均可用，预设响应时间不同 | 优先尝试响应时间较短的镜像 |
| M02 | 首个镜像返回404，第二个镜像提供完整文件 | 从第二个镜像获取并保存正确文件 |
| M03 | 只有第二个镜像的延迟分数为有限值 | 优先尝试第二个镜像 |
| M04 | 与首个镜像的连接被重置，第二个镜像可用 | 改用第二个镜像下载，清理临时文件 |
| M05 | 唯一镜像的延迟分数为`Inf`，但可正常下载 | 仍尝试该镜像并完成下载 |
| M06 | 两个镜像均返回服务器错误 | 保留原文件并报告两个地址的错误 |
| M07 | 两个镜像的延迟分数均为`Inf`，且下载均失败 | 按目录顺序依次尝试两个地址 |
| M08 | 缓存目录中有同名旧文件，两个镜像均返回错误 | 下载失败后，原有正式文件和旧缓存均保持不变 |
| M09 | 缓存目录中有同名旧文件，镜像可正常下载 | 以通过校验的新文件更新正式文件，旧缓存保持不变 |
| M10 | 镜像返回含HTML错误信息的内容，字节数与参考文件相同 | 通过SHA-256校验识别内容差异，保留原文件 |
| M11 | 传输中断，收到的文件不完整 | 清理临时文件，保留原文件 |
| M12 | 本地正式文件已通过校验 | 直接使用本地文件，无需访问镜像 |
| M13 | 下载文件的字节数符合记录，SHA-256摘要不符 | 拒绝替换原文件并清理临时文件 |

M01—M13的原始记录、候选访问顺序和逐次状态位于`论文/experiments/03_03_data`，汇总结果分别对应65次独立运行和两个操作系统环境中的130次获取记录。


### S6.2 不同网络环境下的访问结果

选取`SC_2X_1Y_V1`、`SLA_2X_1Y_V1`、`ELEV_4X_1Y_V1`和`CH_20X_1Y_V1`。每个标签在每种条件下访问同一镜像3次。下表分母为尝试次数，分子为下载完成且文件大小和SHA-256均与目录记录一致的次数。两组校外观测分别列出初始条件和调整访问条件后的结果。

**表S4 机构FTP和Zenodo在不同访问条件下的下载结果**

| 网络环境与访问条件 | FTP超时时限（s） | Zenodo超时时限（s） | FTP成功次数/尝试次数 | Zenodo成功次数/尝试次数 |
|---|---:|---:|---:|---:|
| 校内，Windows | 120 | 120 | 12/12 | 12/12 |
| 校外，Windows，初始设置 | 20 | 20 | 0/12 | 3/12 |
| 校外，Windows，调整超时时限 | 10 | 300 | 0/12 | 12/12 |
| 校外，macOS，默认域名解析 | 60 | 60 | 0/12 | 0/12 |
| 校外，macOS，指定Zenodo域名解析地址 | 未再次访问 | 240 | — | 12/12 |

两处校外网络访问机构FTP时均出现连接超时。macOS环境中首次访问Zenodo时域名解析失败，随后指定了解析地址并调整了超时时限。上述结果对应各次观测时的网络条件，不宜据此估算镜像的长期可用率。原始记录见`experiment_data/03_03/real_ftp_zenodo/`下的`campus-20260815`、`offcampus-20260809`、`offcampus-20260809-t300`和`macos_offcampus`目录。

## S7 术语、目录覆盖与ERA5降水数据修订

### S7.1 操作性定义

- **可信分发（trustworthy distribution）**：版本化目录、镜像回退和独立临时文件共同组织获取；对于登记了`SIZE`和SHA-256的条目，可在严格模式下核验内容身份后再进入正式目录。该术语关注目录登记对象与下载内容的一致性，数据源真实性、科学质量和长期服务可用性分别由上游质控和运行环境记录。
- **模式就绪（model-ready）**：标准化数据集经格点索引、字段组织、时间轴构建和量纲衔接后形成满足本文所测试Emerald初始化接口的数据结构，并可完成60 s首步。本文的评价范围集中于数据组织、初始化和首步接口运行。
- **跨操作系统运行一致性**：固定依赖和既定测试路径在Windows、macOS和Linux中的结构、数值、摘要和状态结果满足相同判据，用于描述核心实现的跨平台运行一致性。

### S7.2 数据库文件及校验信息

2026年8月15日的目录快照共包含1179个条目，均登记了机构FTP地址。其中，72个条目登记了多个下载地址，14个条目同时登记了文件字节数和SHA-256。统计记录见`experiment_data/03_07/catalog_audit/catalog_coverage_summary.toml`。该统计反映当日目录的登记情况。目录文件本身的SHA-256摘要为`fed5d6e2c8cf1ea73ef7e698523c7d9c01d513e9904951c7efb5a8ceacbd0482`，用于识别本次统计所用的目录版本。各条目中的`SHA256`则对应各自的NetCDF文件。S6.2仅比较机构FTP和Zenodo，未测量ScienceDB的访问情况。

### S7.3 数据标签与文件修订

ERA5降水数据集提供真实修订案例。逻辑标签保持`PPT_ERA5_1X_1H_2020_V1`，修订后的物理文件为`PPT_ERA5_1X_1H_2020_V1_R1.nc`。原V1物理文件保留，目录将V1逻辑标签的URL指向R1并登记：

- 字节数：`1102213097`；
- SHA-256：`1ae6b80512fac97e6b3e609c02ea126858256cf9153ead1335b5bf8d59fe7725`；
- 全新Collector按V1逻辑标签首次获取R1并通过严格完整性核验；
- 第二次调用复用正式缓存，没有再次访问网络；
- 获取过程未遗留`.part`临时文件。

原始文件V1和修订文件R1沿用同一数据标签，可通过文件名和各自的SHA-256摘要加以区分。原始记录见`experiment_data/03_09/ftp_r1_release_result.toml`和`experiment_data/03_09/collector_ftp_r1_result.toml`。

## S8 代码版本、数据修订与实验记录

正文中的模块划分、图形界面及本材料S1和S5.1的调用示例对应[科大GitLab上的GriddingMachine开发版本](https://git.ustc.edu.cn/emerald/griddingmachine/-/commit/f50b6f5bbfb89efc52cb3a54b53347f0b8257300)。Cartographer和Curator随主程序提供，图形界面和服务器分别位于`gui`和`server`。正文实验结果沿用以下版本的运行记录。

主体实验所用的GriddingMachine、GriddingMachineDatasets和Emerald代码分别对应`griddingmachine-paper-2026-v1`（`11631d624f4847c5e34d2c4ff3cd762359a80c05`）、`griddingmachine-datasets-paper-2026-v1`（`b2d25b0544dca462168c7421d2c40dbbba652bce`）和`emerald-paper-2026-v1`（`e56a57db9a9ba28eca8489061c92aa9c629f44c2`）。GriddingMachine.jl发布分支的多语言下载程序及核验记录见提交`a2baba10e5bb3498d8a2a4114f19c58b8937ddbc`中的`clients/VALIDATION.md`。后续提交`a15709f3d0411b72a51fa93feb6a9e91766fc21f`补充了服务器接口的导出，未用于重新测量正文中的实验结果。

以下路径均相对于研究材料仓库根目录。

- 两种分发方式的测量结果见`论文/experiments/03_02_data/pilot_windows_summary.csv`和`论文/experiments/03_02_data/pilot_macos_summary.csv`。时间降幅的分母为归档方式的中位时间，外层压缩节省的传输量以原NetCDF文件大小为基准。
- 镜像访问和目录覆盖记录分别见S6.2和S7.2。降水修订文件的标识和摘要见S7.3。
- 陆面格点记录见S1.4。ERA5各文件的大小和SHA-256、逐小时序列比较、时间轴及模式状态见`experiment_data/03_09/real_era5_result.toml`。相应程序见`论文/experiments/03_09_data/run_real_era5_case.jl`。
