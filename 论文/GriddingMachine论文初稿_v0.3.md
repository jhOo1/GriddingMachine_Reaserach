# 面向地球系统模式的全球网格数据库：GriddingMachine框架更新与应用

**姜皓**^1　**陶善飞**^1　**王玉杰**^1,2,*

^1 中国科学技术大学风云卫星遥感联合实验室，安徽 合肥 230026

^2 崂山实验室，山东 青岛 266237

第一作者：姜皓（hao.jiang@mail.ustc.edu.cn）

\* 通讯作者（wyujie@ustc.edu.cn）

## 摘要

气候和地球系统模拟依赖区域至全球尺度的网格数据进行参数初始化及结果验证。尽管当前数据大多已采用NetCDF、HDF、GeoTIFF等标准格式，不同数据源在处理规则、单位、数据标识和网络分发方式等方面仍存在差异，研究人员往往需要针对各自模式重复整理和维护数据库，增加了模式持续更新与验证的工作量。本文在2022版GriddingMachine（v0.2）的基础上，围绕数据预处理、分发和读取进行进一步改进。在数据预处理方面，新版GriddingMachine（v0.5）提供了标准化的数据处理流程和可视化工具，以便数据提供方进行数据预处理及验证。在数据分发方面，我们将定期更新的数据库文件上传至Zenodo，以保证每个版本的数据库的可追溯性，同一版本的数据库文件也可通过中国科学技术大学的GitLab提供下载；同时，我们将NetCDF数据文件上传至Zenodo和ScienceDB上，降低数据的获取难度。在数据读取方面，我们进一步提供了读取多源数据集合的功能，例如一次性获取陆面模式所需的初始化参数和气象驱动，为模式运行提供更便利的输入。新版GriddingMachine实现了数据IO功能（如数据处理和读取）和数据分发（如数据库和数据文件）的分离，使得新数据的更新独立于软件版本。此外，我们还完善了Matlab、Octave、Python和R语言对新版数据的自动下载支持，并新增C和Fortran语言的自动下载支持，以更好地服务地球科学研究与应用。

**关键词：** 地球系统模式；全球网格数据库；数据标准化；NetCDF；数据完整性；模式输入

**A Global Gridded Database for Earth System Models: Advances and Applications of GriddingMachine**

**Hao JIANG**^1, **Shanfei TAO**^1, **Yujie WANG**^1,2,*

^1 Joint Laboratory of Fengyun Remote Sensing, University of Science and Technology of China, Hefei 230026, Anhui, China

^2 Laoshan Laboratory, Qingdao 266237, Shandong, China

First author: Hao Jiang (hao.jiang@mail.ustc.edu.cn)

\* Corresponding author (wyujie@ustc.edu.cn)

## Abstract

Climate and Earth system modeling depends on gridded data at regional to global scales to initialize their parameters and validate their simulation results. While most datasets already use standard formats such as NetCDF, HDF, and GeoTIFF, differences in their processing rules, units, data identifiers, and distribution methods still require researchers to organize and maintain databases for each model, unnecessarily impeding continued model development and evaluation. Building on GriddingMachine v0.2 released in 2022, we present the updated framework (v0.5) with improved data preprocessing, distribution, and reading. For data preparation, we introduce a standardized and visual workflow to facilitate data processing and validation. For data sharing, we move the library file to Zenodo as well as GitLab to enhance the traceability of the database; the NetCDF data files are shared through Zenodo and ScienceDB. For data reading, we further provide functions to read collections of data from multiple sources in a single call, such as initialization parameters and meteorological forcing for land surface modeling. Our updated framework separates the core data I/O features from the distribution of the database, so that new data can be shared independently of software releases. Besides, we also update the API for Matlab, Octave, Python, and R, and add new support for C and Fortran to better serve the Earth science communities.

**Keywords:** Earth system models; global gridded database; data standardization; NetCDF; data integrity; model input

## 1 引言

地球系统模式的参数初始化、边界条件设置、气象驱动和结果验证均依赖于区域至全球尺度的网格数据。这些数据通常由不同研究团队和业务机构提供，且文件格式常常不同；此外，同种格式数据的坐标排列、空间与时间分辨率、变量含义、单位和缺失值的表示也存在差异。为此，研究人员经常需要在获取数据后，进行额外的数据转换和格式处理。此类工作往往随各模式的需求分别开展，且在源数据或模式接口更新后，相应程序和输入文件还需持续维护。因此，减少同类数据的重复整理、在更新中保持数据读取的一致性、降低数据应用的门槛，依旧是数据共享与应用中的亟需解决的问题。

如Google Earth Engine的云计算平台通过改善数据表达、发现、访问及计算，提升了大尺度地学数据的访问和分析能力[1]。然而，在将这些数据用于本地气候和地球系统模拟时，研究人员仍需根据模式要求统一网格、变量和单位，并在源数据更新后维护处理规则，以保证数据版本与模式输入之间的对应关系。因此，标准化的数据转换规则、清晰的数据标识和自动化的数据获取，是衔接数据共享与本地模式应用的重要基础。Wang等[2]于2022年做了初步尝试，发布了基于Julia语言的GriddingMachine数据库和软件（v0.2）。GriddingMachine首先将常用于地球系统模拟的全球网格化数据整理为具有统一空间和变量约定的NetCDF文件，随后为各数据分配唯一且易于识别的数据标签，最后将数据标签与下载地址保存在GriddingMachine软件包内的Artifacts.toml文件中，借用Julia的Artifacts功能实现数据自动下载。

GriddingMachine项目提供了Julia语言的数据下载、读取以及在线请求的全功能接口，并提供了Matlab、Octave、Python和R的数据下载接口，为多源数据的统一访问提供了一个解决方案。然而，随着数据的增多和应用需求扩展，原有流程在数据维护和模式接入方面亟需改进。例如，v0.2版本的数据存储在加州理工学院的FTP服务器上，存在服务关停风险和数据下载带宽限制；Artifacts.toml文件只能通过GriddingMachine版本更新（即便核心代码不变），且在国内存在网络不稳定的问题；标准已压缩的NetCDF文件仍然再次经外层tar.gz压缩后分发，使用前还需解压，对于大文件非常不友好。此外，获得标准网格数据后，研究人员仍需根据具体模式需求组合参数和气象输入数据，造成不必要的代码重复。针对这些问题，改进应围绕提高数据的安全性、降低数据下载时间成本、软件与数据独立维护、集合数据读取等。

本研究将从数据预处理、分发与读取三个方面更新GriddingMachine，在保证原数据的一致性的同时，降低数据获取的难度。我们同时完善了Matlab、Octave、Python和R语言对新版数据的自动下载支持，并新增了C和Fortran语言的自动下载支持。

## 2 GriddingMachine框架

新版GriddingMachine（v0.5；图1）在原有数据获取与读取功能的基础上，增加了数据标准化处理环节（Cartographer模块）和服务器功能（独立的外部GMServer模块）。GriddingMachine v0.5包含以下5个核心功能模块：Cartographer负责网格数据的标准化与验证，Curator负责标准化数据的共享和数据库文件的维护，Collector负责更新数据库文件和下载数据，Indexer负责读取标准网格数据，Requestor负责获取多源数据集合，也可以向GMServer请求指定格点的数据（用户端无需将整个文件下载到本地）。为方便数据提供方和使用者，我们还提供了独立的图形用户界面和数据服务器，分别用于数据的交互式处理与管理以及远程数据访问。GriddingMachine.jl的安装方法使用如下：

```text
pkg> add GriddingMachine
julia> using GriddingMachine
```

![图1 GriddingMachine框架更新与模块协作](figures/gm-framework.png)

**图1 GriddingMachine框架更新与模块协作** （a）2022版GriddingMachine（v0.2）的预处理、分发、读取与在线请求方式；（b）新版GriddingMachine（v0.5）的数据预处理、分发和读取三个环节。Cartographer结合源数据与YAML配置生成标准NetCDF文件；Curator核验公开文件并登记下载地址，数据文件与数据库文件`Artifacts.yaml`分别维护，Collector依据目录获取文件，Indexer读取格点数据，Requestor可据此组合多源数据；（c）GMServer在服务端复用Collector和Indexer，Requestor按数据标签、经纬度和周期请求并接收格点数据。实线表示数据传递，虚线表示配置、目录或请求信息。

**Fig. 1 Framework updates and module interactions in GriddingMachine.** (a) Preprocessing, distribution, reading, and online requests in GriddingMachine v0.2, released in 2022. (b) Data preprocessing, distribution, and reading in v0.5. Cartographer produces standard NetCDF files from source data and YAML configurations. Data files and the catalog, `Artifacts.yaml`, are maintained separately; Curator registers verified files, Collector retrieves them, Indexer reads grid cells, and Requestor assembles multisource data for a given location. (c) GMServer reuses Collector and Indexer on the server. Requestor sends a data label, coordinates, and a cycle index and receives grid-cell data. Solid arrows represent data transfer; dashed arrows represent configuration, catalog, or request information.

### 2.1 Cartographer：数据标准化处理

Cartographer模块提供数据标准化及验证功能，方便研究人员将不同来源的网格数据整理为GriddingMachine采用的标准NetCDF文件。标准文件沿用v0.2的规则经纬网与变量约定[2]：以经度、纬度为前两维，可选第三维表示时间维度，如月份；数值以实际物理值保存，变量说明和单位也会一并被保留；读取时，缺失值统一用`NaN`表示。具体约定详见表1。为方便用户，我们提供了基于Python编写的可视化软件，进一步简化数据预处理流程。

**表1 GriddingMachine标准NetCDF文件的主要约定**

**Table 1. Main conventions for standard NetCDF files in GriddingMachine.**

| 规范要素 | 标准化约定 |
| --- | --- |
| 文件与网格 | 同一版数据库中，每个标签对应一个NetCDF文件，采用全球规则经纬网 |
| 维度顺序 | Julia数组的前两维为经度（lon）和纬度（lat），第三维（ind）可表示时间、土层或植物功能型等 |
| 坐标方向 | 经度自西向东从（−180～180），纬度自南向北（−90～90），坐标值对应格点中心 |
| 数据与元数据 | 主变量data保存实际物理量值，变量属性记录说明和单位。可选的不确定性变量std与data形状相同（如果std不存在，则返回`nothing`。若std中某一格点的数值缺失，则返回NaN） |
| 范围与缺失值 | 超出设定范围的数值按缺失值处理，读取时未填补的缺失值以NaN表示 |
| 处理记录 | 在变量属性中记录维度调整、坐标重排、数值换算和缺失值填补等操作 |

Cartographer标准化功能通过YAML配置文件实现，用户可以直接编辑或本地交互式界面生成YAML配置文件，在里面说明输入文件、相应变量、维度信息、数据单位、数值有效范围以及缺失值处理方案。在新增或更新同类数据时，只需根据新数据修改配置中的相应设置即可继续使用已有程序。对于经纬度范围覆盖全球、北向朝上的GeoTIFF数据（EPSG:4326），研究人员还可以在图形用户界面中选取所需的波段，先将其转换为NetCDF文件，再交给Cartographer处理。如果源数据使用非规则网格或投影方式，需要先预处理成规则经纬格式，再交给通用程序处理。

程序读取并检查配置后，会先把数据的维度顺序和经纬度排列调整到统一标准。比如，源数据的维度顺序是“纬度、经度”，纬度从北向南排列，经度范围为0°--360°，程序就会将维度改为“经度、纬度”，把纬度改为从南向北排列，再将经度及对应的数据重新排序，使经度范围变为−180°--180°，并从西向东排列。调整时，数据会随坐标一起移动，保证每个数值仍对应原来的地理位置。之后，程序会按配置中的缩放系数和偏移量换算数值，并将超出有效范围的值标记为缺失值。

缺失值填补策略由配置文件中的 `GAPFILL` 字段控制。研究人员可以根据变量的物理含义，保留原有的缺失值，也可以用常数或均值填补陆地区域的缺失值。例如，处理海拔数据（ELEV）时，我们用0填补陆地区域的缺失值。除了填补缺失值，程序还可以根据数据覆盖要求，检查陆地区域或整个数据范围内是否存在缺失值；对于类别数据，也可以将数值转换为整数。具体配置方法和字段说明见补充材料S3。

在处理数据的过程中，程序会生成带经纬度坐标轴的空间分布图，以便研究人员最终确认数据的位置和方向。以叶面积指数为例，研究人员可以在同一界面中设置处理规则，逐期查看叶面积指数的空间分布（图2a、b）。切换时段时，同一变量的色标范围保持不变，便于直接比较不同季节植被的变化。若同时提供了不确定性数据，还可以分别检查两个变量。确认无误后，程序会按数据标签保存标准文件，并将实际执行的维度调整、数值换算及缺失值填补等变更写入NetCDF变量属性。文件被保存后，文件验证程序会检查维度和变量、数组形状、数值范围及缺失值分布；有些陆地区域数据要求有完整的变量，我们的程序还会结合相应分辨率的陆地掩膜，检查陆地格点是否存在缺失值。此外，程序每对原始数据处理一次，便生成一次更改记录，并保存在参数的属性之中。我们会将记录处理规则的配置文件、对应的配置规范版本（`SCHEMA_VERSION`），以及本次处理所用的输入数据和代码运行环境一起保存，方便日后在相同条件下重新处理数据。确认文件无误之后，我们在登记数据时计算并保存文件的SHA-256哈希值，以保证下载的数据和标准化之后的源文件相同。

配置完成后，研究人员可以直接在图形用户界面中处理数据，也可以在Julia中调用Cartographer模块。

```julia
using GriddingMachine.Cartographer
# Process source data using the prepared YAML configuration.
process_dataset!("dataset.yml")
```

这里的`dataset.yml`记录了输入文件和相应的数据处理规则。

![图2 GriddingMachine的图形用户界面](figures/gm-interface.png)

**图2 GriddingMachine的图形用户界面** 以2019年MODIS叶面积指数为例。（a）选取变量并设置处理规则。（b）查看第25期的空间分布，切换时段时保留同一色标。（c）登记已公开的文件。（d）按标签查找原文件和修订文件。

**Fig. 2 Graphical user interface of GriddingMachine.** The example uses the 2019 MODIS leaf area index. (a) Variable selection and processing rules. (b) Map for the 25th period, with a common color scale across periods. (c) Registration of a publicly available file. (d) Tag search for the original and revised files.

### 2.2 数据与数据库文件共享

GriddingMachine的标准化数据以单个NetCDF文件作为共享单元，每个文件分配一个唯一的数据标识（文件标识规则详见表2），文件名与数据标签对应。2022版GriddingMachine（v0.2）将NetCDF文件经外层tar.gz压缩后分发，使用前需要解压；新版GriddingMachine（v0.5）直接分发NetCDF文件，使下载后的文件可以直接用于读取，减少了数据处理、数据获取与使用之间的处理步骤。

**表2 GriddingMachine数据标识的组成及含义**

**Table 2. Components of a GriddingMachine dataset tag**

| 组成 | 示例 | 含义 |
| --- | --- | --- |
| 数据类别 | `LAI` | 叶面积指数（Leaf Area Index） |
| 数据来源 | `MODIS` | 中分辨率成像光谱仪（Moderate Resolution Imaging Spectroradiometer）数据产品 |
| 空间分辨率 | `2X` | 经度和纬度方向上每度各划分为2个格点，即0.5°×0.5° |
| 时间分辨率 | `8D` | 每8日一期 |
| 年份 | `2020` | 数据对应的年份 |
| 版本号 | `V1` | 第1版数据 |
| 修订号 | `R1` | 在原版本基础上的第1次修订 |

注：示例标签为`LAI_MODIS_2X_8D_2020_V1`。数据来源和年份按需列出。若文件经过修订，可在文件名的版本号后加上`_R1`等修订标识。

标准文件通过检查后，数据提供方可以用Curator将文件上传到相应的数据存储平台。对于已经公开的数据，只需提供文件的下载地址，便可直接登记，无需再次上传。文件通过超文本传输协议（HTTP/HTTPS）或文件传输协议（File Transfer Protocol，FTP）地址提供下载，同一数据标签可登记多个镜像。我们将标准化后的文件上传到Zenodo和ScienceDB等科研数据平台上共享（HTTP/HTTPS），同时在内网FTP服务器上保存一份镜像。通过这种方式，使用的数据就不必只靠某一台机构服务器来提供，研究人员也能从不同地址下载同一份文件。实际应用中，GriddingMachine的Collector模块会根据服务器的ping值自动从最快的服务器上下载。

将文件上传至Zenodo、ScienceDB或者其他服务器上之后，对于每个待分享的数据，我们便有了以下信息：数据标识、下载地址以及SHA-256哈希值。除此之外，我们还需要定义文件在本地的保存位置，以方便系统地管理。以上四条信息是数据库文件的基础组成（如下所示为数据库文件的一个数据信息）。

```yaml
# One download address from the existing LAI catalog entry.
LAI_MODIS_2X_8D_2020_V1:
  PATH: "public/v0"
  SIZE: 13936426
  SHA256: "fda32f694a38d9d3c5244cd5bd739825c7441c918d91e56442a553ab4fa5d0df"
  URL:
    - "https://zenodo.org/records/17732092/files/LAI_MODIS_2X_8D_2020_V1.nc"
```

数据库文件（`Artifacts.yaml`）被用来记录数据标签、文件位置、下载地址和文件的SHA-256摘要等信息。我们将原来放在软件包内的`Artifacts.toml`改为单独维护的`Artifacts.yaml`。在后续新增数据或调整下载地址时，只需更新数据库文件，不用同时发布新版软件。文件采用YAML文本格式，我们会在Zenodo上保存它的不同版本。同一版本的数据库文件也可以存放在中国科学技术大学的GitLab上，作为另一个下载来源。研究人员也可以保留试验时使用的数据库文件，方便日后查看当时用了哪些数据，以及这些数据的下载地址。

数据库文件以数据标签为索引，每条记录包含数据文件的本地存储路径（`PATH`）和一个或多个下载地址（`URL`）。登记时，Curator会计算标准NetCDF文件的字节数（`SIZE`）和SHA-256摘要（`SHA256`），并从待登记的地址重新下载文件。两项信息都与本地文件一致后，程序才将相应的下载地址和校验信息写入数据库文件（图2c）。各字段的登记情况见补充材料S7.2。

上例列出了2020年中分辨率成像光谱仪（MODIS）叶面积指数数据的一个下载地址。若同一文件存放在多个平台，可将相应的地址依次列在`URL`下。

使用时，研究人员不必记住完整的数据标签。比如，在图形用户界面中输入`LAI_MODIS`，就可以从本地数据库文件中查到不同年份的叶面积指数数据。再输入年份，便可进一步查看相应文件的版本及下载地址（图2d）。

本文使用的数据库版本共收录1179个数据条目，涵盖高程、陆地掩膜、土壤水力性质、植被结构、叶片属性和气象驱动等。其中，地形和土壤数据主要用于描述格点的基础陆面条件，植被数据可反映季节变化，逐时气象数据则用于驱动模式运行。例如，高程数据通常不区分年份，按年提供的叶面积指数数据则在标签中注明年份。这些条目均记录了机构FTP下载地址，其中一部分还提供了Zenodo镜像。本文所用数据库的版本和条目统计见补充材料S7。

### 2.3 Collector：数据自动化下载

Collector会根据数据库文件下载数据，并且管理已经下载到本地的文件。使用的时候程序会先读取本地的`Artifacts.yaml`，如果本地没有这个文件，就会从配置好的远端地址获取。如果本地已有数据库文件，但没有查到所需的数据标签，程序默认会更新一次数据库，再按原标签查找。研究人员也可以根据需要指定数据库文件的来源，或手动更新数据库，以获取新增或修订后的数据。更新时，程序会先检查新文件的结构和字段，确认无误后再替换本地文件，并保留上一个可用版本。若指定了所用版本的SHA-256摘要，程序还会核对下载的数据库文件是否与该版本一致。

获取数据时，Collector会先根据数据标签，看看本地有没有符合数据库文件记录的文件。有的话就直接返回文件的本地路径，不再重复下载；如果没有或已有文件不符合记录，就按记录中的地址下载。程序将下载的文件暂存到本地。Collector按数据库中已有的记录核对文件大小和SHA-256摘要。早期登记的文件若只提供了其中一项，程序就检查这一项。启用严格校验时，这两项信息都须齐全，且均与下载的文件一致。检查通过后，程序才将文件移至正式位置。如果某个镜像无法访问，或者下载的文件没有通过检查，程序会换一个镜像继续尝试。即使所有地址都下载失败，也不会删除原有文件。获取数据库文件和数据文件时，程序会分别查看可用的下载地址。只有一个地址时，程序直接下载。若有多个地址，程序会通过ping比较各服务器的响应时间，优先尝试响应较快的地址。除了获取单个数据集，研究人员也可以按选定的标签批量同步数据，或同步整个数据库中的数据，方便管理本地文件。数据库文件的字段说明和调用示例可见补充材料S2。

例如，更新数据库文件后，可按上述叶面积指数数据的标签获取文件：

```julia
using GriddingMachine.Collector
# Refresh the catalog and obtain the local NetCDF path.
update_database!()
file_path = download_dataset!("LAI_MODIS_2X_8D_2020_V1")
```

得到的`file_path`是本地NetCDF文件的路径，可直接用Indexer读取该文件。

除了Julia的Collector，我们还完善了Matlab、Octave、Python和R的自动下载接口，并增加了对C和Fortran的支持。这些接口虽然使用的语言不同，但实际调用的都是同一个Python下载程序，所以使用前需要先准备好Python 3运行环境。下载时，可以直接在程序里提供文件URL，也可以通过本地数据库文件中的数据标签，告诉程序要下载哪个文件。按标签下载时，这6种语言的接口都按数据库文件中列出的顺序尝试各个地址，并根据已有的校验信息检查下载的文件。文件下载好后，就可以用对应语言的NetCDF工具读取数据。具体怎么调用，可以参考补充材料S5。

### 2.4 Indexer：数据及数据集读取

Indexer负责从标准文件中读取网格数据。在此基础上，Requestor可以将不同来源的数据整理成模式所需的参数和气象驱动。如果只需要某一个变量，可以用单文件接口；如果需要模式运行所需的多种参数或气象数据，就可以用集合接口。因为这些数据可能来自不同来源，空间分辨率、时间安排和字段定义不一定相同，所以集合读取不只是把各个文件读出来，还需要提取目标位置的数据，再根据集合的要求整理时间序列和相应字段。使用时只要指定集合名称、年份和位置，就能得到所需的参数或气象驱动数据。

#### 2.4.1 标准网格数据读取

读取标准网格数据时，研究人员可以向`read_dataset`提供本地NetCDF文件路径，也可以直接使用数据标签，再根据需要指定位置和周期。使用数据标签时，Collector会自动获取对应文件，无需手动查找路径。接口默认读取主变量`data`；如果文件中还保存了原始数据变量`raw_data`或与主变量形状相同的不确定性变量`std`，也可以指定读取。如果文件中没有`std`变量，读取该变量时返回`nothing`。已有变量中某一格点的数值缺失时，则用`NaN`表示。读取时，维度、单位和缺失值的处理均遵循标准文件的约定。

以同一叶面积指数数据和北美通量观测站US-NR1的位置为例，4种读取方式分别为：

```julia
using GriddingMachine.Indexer
tag = "LAI_MODIS_2X_8D_2020_V1"
# Read all grid cells and cycles.
data = read_dataset(tag)
# Read the spatial slice for the eighth cycle.
layer = read_dataset(tag, 8)
# Read all cycles at the target grid cell.
series = read_dataset(tag, 40.0329, -105.5464)
# Read the eighth cycle at the target grid cell.
value = read_dataset(tag, 40.0329, -105.5464, 8)
```

上述调用依次返回全部空间与周期数据、第8个周期的空间切片、目标格点的周期序列及该格点第8个周期的数值。周期索引的时间含义由相应数据的元数据说明，比如示例中的`8`对应8日序列的第8个周期。

给定经纬度后，Indexer会根据全球规则经纬网的分辨率，确定目标位置对应的数组索引，并读取该格点的数据。这一读取方式沿用第2.1节的标准化约定：文件维度按`(lon,lat[,ind])`排列，经度从西向东、纬度从南向北排列。Indexer本身不进行投影转换、非规则网格转换或空间插值；如果源数据需要上述处理，应在预处理阶段完成，再用Indexer读取。

#### 2.4.2 多源数据集合读取

陆面参数集合把土壤、冠层、叶片、地形、陆地掩膜和植物功能型等数据整理为模式所需的参数。研究人员在使用时只需指定集合名称、年份和经纬度，接口就会根据各数据的网格分辨率，读取目标位置对应的格点数据，再根据该位置的陆面状态组合参数。本文使用的第二套陆面参数集合`gm2`包含14类标准化数据。其中，叶面积指数、叶绿素和冠层聚集度的时间分辨率分别为8日、7日和1个月。程序先处理缺失值，再将各期数值赋给相应日期，得到平年365日或闰年366日的逐日序列。最大羧化速率采用年尺度数据，全年各日取值相同。

在组合参数时，我们分别处理采用C3和C4光合途径的植物，保留它们在叶片光学参数和Medlyn气孔导度模型参数上的差异[3,4]，并根据叶片羧化能力与电子传递能力之间的关系计算相关光合参数[5]。处理后的参数按统一的字段名称保存，程序还会检查所需字段是否齐全、哪些位置仍有缺失值。具体的换算方法和模式适配过程见第3.4节及补充材料S1。

气象驱动集合`wd1`使用8类第五代全球再分析数据（ERA5）[6]，涵盖地表气压、降水、辐射、气温、水汽压亏缺和风速。研究人员指定位置和年份后，接口会读取对应格点全年的逐小时数据，并为各变量配上相应的时间信息。如果全域气象数据已经加载到内存中，也可以直接通过数组索引提取，无需重新读取文件。

这两类集合分别为模式提供陆面参数和气象驱动。本文以Emerald为例，按照该模式要求的字段和单位，将集合中的数据接入初始化和气象驱动接口。用于其他模式时，也可以根据相应的输入要求调整字段和单位。

以同一站点为例，研究人员可以在本地直接调用Requestor的集合读取接口，分别获取2020年的陆面参数和气象驱动，无需启动数据服务器。

```julia
using GriddingMachine.Requestor
# Assemble the land parameter collection at the target grid cell.
land = grid_dict("gm2", 2020, 40.0329, -105.5464)
# Organize the hourly meteorological forcing at the same grid cell.
forcing = grid_weather("wd1", 2020, 40.0329, -105.5464)
```

`land`按字段保存陆面参数，`forcing`组织气象序列及相应时间信息。科研程序可据此提取模式所需字段，无需逐项查找和读取组成集合的数据。

### 2.5 GMServer：数据服务器搭建

GMServer被用来搭建网格数据查询服务，科研程序可以直接从服务器获取指定位置的数据。服务器在收到查询请求后会先通过Collector获取文件，如果本地已有可用文件，就直接使用；查询单个数据集时，服务器调用Indexer读取相应格点的数值。查询陆面参数或气象驱动时，服务器则调用第2.4节介绍的集合读取接口。我们把GMServer单独做成一个服务器组件，这样如果只在本地下载和读取数据，就不用加载Genie网络服务框架的依赖，可以减少安装和首次运行所需的时间。在服务部署过程中，服务提供方需预先配置数据根目录和数据库文件来源，并完成查询接口的注册，随后即可启动 GMServer。

在独立的服务器项目环境中，加载GriddingMachineServer后即可注册查询接口并启动服务：

```julia
using GriddingMachineServer
# Register query routes and start the server on port 5055.
setup_url_input_routes!()
up_servers!(5055)
```

上述调用在5055端口提供查询服务，同机客户端可通过`http://localhost:5055`访问；其他客户端使用部署机器的相应地址。

查询时，研究人员需要提供数据标签或集合名称，并指定经纬度以及所需的年份或周期。服务器会根据这些信息获取对应文件；如果本地已有可用文件，就直接读取，提取所需数据后以JSON（JavaScript Object Notation）文本格式返回，方便科研程序解析和使用。对于单个数据集，如果文件中包含不确定性数据，也可以一并返回。

除了能通过程序发起查询，研究人员还可以在GMServer提供的网页中选择数据、输入位置和周期，并直接查看结果。数据文件由服务器统一下载和缓存，后续查询可以继续使用已下载的文件。因此，客户端只需接收本次查询所需的数据，不必下载完整的网格文件。

### 2.6 Requestor：非下载式数据请求

除了在本地读取多源数据集合，研究人员还可以通过Requestor向GMServer请求指定格点的数据。研究人员通过提供服务器地址、数据标签、经纬度和周期，即可取得所需数值，不需要在本地下载完整网格文件，很方便开展站点分析或模式计算。

对于单个数据集，研究人员既可以请求指定格点所有周期的数据，也可以只获取其中某个周期的数值。如果数据集中包含不确定性数据，接口也会一并返回，并将结果中的缺失值统一转换为`NaN`。具体使用哪种方式，可以根据实际需求选择：如果需要反复使用完整数据，可以先通过Collector下载到本地，再进行读取；如果只关注某个位置，则可以直接通过Requestor获取。两种方式采用相同的数据标签和格点读取规则。

例如，在同一机器启动上述服务后，可请求同一叶面积指数数据在US-NR1附近格点的周期序列：

```julia
using GriddingMachine.Requestor
server = "http://localhost:5055"
tag = "LAI_MODIS_2X_8D_2020_V1"
# Request all cycles and the available uncertainty at the target grid cell.
series, uncertainty = request_site_data(
    server, "research", tag, 40.0329, -105.5464)
```

其中，`research`为请求记录中的使用者标记；`series`返回目标格点的周期序列，`uncertainty`返回文件中可用的不确定性数据，无该变量时为`nothing`。

数据提供方可通过上述模块，将数据整理为标准文件并发布，研究人员则可根据数据标签下载文件、读取数据集合，或通过服务器接口获取指定格点的数据。数据处理规则、数据库文件和数据分发地址分别管理，因此，新增数据或修订已有数据记录时，只需更新相应的数据库记录及分发配置，无需修改数据访问程序的代码。表3按功能环节对比了2022版 GriddingMachine（v0.2）与新版（v0.5）的主要差异。

**表3 GriddingMachine v0.2与v0.5的主要功能比较**

**Table 3 Comparison of the main functions of GriddingMachine v0.2 and v0.5.**

| 功能环节 | v0.2 | v0.5 |
| --- | --- | --- |
| 数据标准化 | 按数据源分别编写处理脚本 | 复用YAML配置，逐层查看空间分布并检查标准文件 |
| 数据文件共享 | 通过机构FTP分发`tar.gz`压缩包 | 通过Curator核验并登记公开地址，直接分发NetCDF文件 |
| 数据库文件 | `Artifacts.toml`随软件包更新 | 独立维护`Artifacts.yaml`，可按标签检索，更新数据时无需同时更新软件 |
| 数据自动获取 | 通过Julia下载、校验并解包 | 可依次尝试多个镜像，按已登记的文件大小或摘要核验后保存 |
| 多语言下载 | 支持Matlab、Octave、Python和R | 新增C和Fortran，6种语言均可按网址或数据标签下载文件 |
| 单文件读取 | `read_LUT`按文件路径读取网格或格点数据 | `read_dataset`可直接按标签或路径读取，保留`read_LUT`作为别名 |
| 多源数据集合读取 | 使用者逐个读取文件并整理模式输入 | 按集合名称、年份和位置提取陆面参数或气象驱动，统一组织时间序列 |
| 在线格点访问 | 通过Requestor请求单个数据集的格点数据 | 独立部署的GMServer还可提供指定格点的陆面参数和气象驱动 |

## 3 应用案例与评价方法

我们以海表温度、高程和叶面积指数为例，分别从格点数值的一致性和首次读取所需的时间评价数据标准化与分发方式的改进。在此基础上，以北美通量观测站US-NR1为例，检验从不同数据源读取的陆面参数和气象驱动能否用于Emerald模式的初始化和首步计算。各案例所用数据及评价指标见表4。各项检验所用的程序版本和数据文件见补充材料S8。

**表4 GriddingMachine框架更新的应用案例与评价指标**

**Table 4 Application cases and evaluation metrics for the GriddingMachine framework updates.**

| 评价内容 | 数据与对照方式 | 主要评价指标 |
| --- | --- | --- |
| 数据标准化 | 31组受控实例、高程数据重复处理及OISST独立解码对照 | 格点位置、缺失值分布、逐点差值和文件摘要 |
| 文件分发 | 高程和叶面积指数数据分别以NetCDF文件和`tar.gz`压缩包分发 | 首次读取用时、传输量及同时保留的文件总大小 |
| 目录与镜像 | ERA5降水文件修订、13种受控情形及4个数据集的双镜像访问 | 标签与文件的对应关系、下载成功次数、文件完整性和本地复用 |
| 模式输入 | 在US-NR1站点读取14类陆面数据和8类气象驱动，在撒哈拉格点核对植被判定 | 格点判定、参数字段、逐小时差值、时间轴及模式初始化和首步状态 |
| 跨环境使用 | 3个操作系统上的核心功能测试及6种非Julia语言的下载测试 | 与参考值的一致性、文件完整性及下载失败时的文件状态 |

### 3.1 网格数据标准化与一致性检验

#### 3.1.1 受控数据转换与重复处理

调整经纬度的排列顺序时，即使数值范围没有变化，数据也可能与原来的地理位置错开。为此，我们构造了两组参考数组，二维数组中各格点的取值由经纬度索引确定，三维数组中各格点的取值还随周期而变化。这样，调整维度顺序、翻转坐标或平移经度后，便可逐点核对数值与位置的对应关系。

对于需要换算的变量，我们还核对了线性换算的结果、有效范围以外的数值和缺失值的处理，以及主变量与不确定性变量的对应关系。

31组实例中，29组在Windows、macOS和Linux上按相同的判据自动检查，另两组通过人工判读空间分布图，检查能否识别南北方向反转的情形（补充材料S4）。

我们分别为二维数据、带有不确定性变量的三维数据和需要调整经纬度的数据生成YAML配置，并将标准化结果与参考数组比较。随后，将标准文件登记到数据库中，按标签重新下载和读取，逐点核对发布前后的数值。

为检验重复处理对已有标准文件的影响，我们将同一份高程数据（ELEV）连续处理3次，保留原有维度和缺失值，不进行缩放或有效范围过滤。每次均逐点核对经纬度和高程，并比较3个输出文件的SHA-256摘要。

#### 3.1.2 OISST数据的独立解码对照

我们选用美国国家海洋和大气管理局国家环境信息中心（NOAA/NCEI）发布的逐日最优插值海表温度（Optimum Interpolation Sea Surface Temperature，OISST）V2.1数据[7]。这里用的是2022年2月25日的AVHRR-only产品，空间分辨率为0.25°。源文件中海表温度变量按时间、垂向层、纬度和经度排列，Julia读取后的数组形状为1440×720×1×1。经度从0.125°递增至359.875°，温度以16位整数存储。

由于垂向和时间两个维度的长度都是1，预处理程序可以直接取出当天的二维海表温度数据，再把文件中的整数换算成摄氏温度。之后，程序按配置把经度调整到[−180°, 180°)范围内，温度数据也随经度一起重新排列。我们把海表温度的有效范围设为−3～45 °C，并保留原有的缺失值。

作为独立对照，我们直接读取源文件中未经缩放的整数，将−999标记为缺失值，其余数值按缩放因子0.01和偏移量0换算为摄氏温度，再根据原始经度单独计算各列在新网格中的位置。我们将3次标准化处理的结果分别与这一对照逐点比较，并在通过本机HTTP服务按标签下载、用Indexer读取文件后，再次核对坐标、缺失值分布和海表温度。

### 3.2 文件分发方式与首次读取时间

我们选取二维高程数据和三维8日叶面积指数（Leaf Area Index，LAI）数据，比较直接分发NetCDF文件和打包后分发两种方式。两个NetCDF文件均已采用4级zlib压缩，打包时再用6级gzip压缩为`tar.gz`文件。解包后核对文件摘要，确保比较的是同一份数据。

为减少公网带宽变化的影响，我们在Windows（环境A）和macOS（环境B）上分别通过本机HTTP服务传输文件。缓存预热后，按随机顺序对每种组合测量10次。首次读取用时从发出下载请求算起，至读出第一个数值为止，下载压缩包时包括解包时间。我们用Bootstrap法估计中位数的95%置信区间，并以压缩包方式的中位数为基准计算用时缩短的百分比。同时记录传输量和本地文件占用的空间，后者在解包后按压缩包和NetCDF文件的大小之和计算。

### 3.3 目录更新与多镜像获取

以ERA5降水文件的单位修订为例，我们保持软件版本和数据标签不变，只更新数据库文件中的下载地址、字节数和SHA-256摘要。清空本地缓存后，连续两次按同一标签读取数据，核对首次下载的文件版本和再次读取时的本地文件复用情况（补充材料S2）。

我们在Windows和macOS上分别设置了13种镜像访问和本地文件状态的组合，每种重复5次。通过预设镜像的响应时间、连接状态和返回内容，检查Collector尝试各地址的顺序、下载失败时原文件是否保留，以及临时文件是否清理（补充材料S6）。

我们还选取同时登记了机构FTP和Zenodo地址的4个数据集，分别在中国科学技术大学（以下简称中科大）校内网和两个校外网络中下载。每种条件下，每个数据集从每个受测镜像下载3次。只有文件大小和SHA-256摘要均与数据库记录一致，才计为下载成功。各次访问的超时时限和域名解析设置见补充材料S6。

### 3.4 多源数据的集合读取及其在Emerald模式中的应用

陆面模式的参数通常来自空间分辨率不同的多个数据集。我们选取2020年陆面参数集合`gm2`，分别输入US-NR1站点（40.0329°N、105.5464°W）和撒哈拉地区一个格点（23°N、13°E）的经纬度，比较有无植被覆盖时的读取结果。以US-NR1为例，我们先按各数据集的分辨率，分别读取站点所在格点的高程、陆地掩膜和叶面积指数，再和一次性读取整个集合得到的结果比较。此外，我们还检查了随季节变化的参数在一年中各天的取值、土壤分层和植物功能型组成。

整理逐日参数时，我们将叶绿素、叶面积指数和冠层聚集度的各期数值分别赋给相应日期，最大羧化速率则全年采用同一年值。计算叶片光学参数和Medlyn气孔导度模型参数时，C3植物按各功能型在C3植物中所占的比例加权，C4植物采用相应功能型的参数[3,4]。最大电子传递速率依据叶片羧化能力估算[5]，换算系数及单位见补充材料S1。

气象驱动取自2020年ERA5集合`wd1`[6]，包括地表气压、降水、漫射和直射短波辐射、长波辐射、气温、水汽压亏缺和风速。8个文件的数组形状均为360×180×8784。US-NR1所在的1°格点中心为40.5°N、105.5°W。为了核对集合读取的结果，我们还从这8个NetCDF文件中分别读出同一格点全年的数据，逐小时比较每个变量的取值。

为核对模式计算太阳位置所用的时间轴，我们以协调世界时每小时的中点为准，按站点经度计算地方平太阳时和浮点年积日（FDOY），逐小时与集合接口的输出比较。随后，将陆面参数和气象驱动读入Emerald，检查初始化时的大气状态以及运行一个时间步（60 s）后的大气和土壤状态。

### 3.5 跨系统运行与多语言下载

我们在Windows、macOS和Linux上采用相同的软件依赖和参考数据，核对数据标准化、目录更新及数据读取的结果，并用同一组合成数据检验Emerald的输入接口。真实数据案例和网络访问的运行环境见补充材料S5和S6。

我们分别用Matlab、Octave、Python、R、C和Fortran按网址和数据标签从本机HTTP服务下载同一份文件，逐字节与参考文件比较，并核对文件大小和SHA-256摘要。此外，还检查了首个镜像无法访问时能否切换镜像，以及校验失败时能否保留原文件。

## 4 结果

标准化处理保留了各格点的数值和地理位置。对于已经压缩的NetCDF文件，直接分发虽略微增加了传输量，却缩短了从发出请求到首次读出数据的时间。

### 4.1 标准化前后的格点一致性

#### 4.1.1 受控转换与高程数据重复处理

29组非交互实例在3个操作系统上的处理结果均与预期一致。调整维度顺序、翻转坐标和平移经度后，各格点的取值仍与其地理位置一一对应。从两组空间分布图中也可辨别出南北方向反转的情形。研究人员更新本地数据库后，按标签下载并读取的数据也与发布前的参考数组逐点一致。

ELEV的1440×720个格点均有有效值，高程范围为−415.5～5 357.7002 m。连续3次处理均保留了原始坐标和高程值，3个输出文件的SHA-256相同。

#### 4.1.2 OISST经度重排与温度核对

经度重排后，OISST网格从−179.875°向东延伸至179.875°，纬度从−89.875°向北延伸至89.875°（图3）。直接从源文件解码得到的691 150个有效格点和345 650个缺失格点，在标准化处理后仍分别对应原来的位置。有效格点的海表温度为−1.80～32.39 °C，与独立解码值的最大绝对差为0 °C。

3次生成的标准文件具有相同的SHA-256摘要。按标签重新下载并用Indexer读取后，坐标、缺失值分布和海表温度仍与独立解码结果逐点一致。

![图3 OISST V2.1海表温度标准化及独立核对](overleaf/figures/Figure2.png)

**图3 OISST V2.1海表温度标准化及独立核对** （a）2022年2月25日全球海表温度分布。（b）提取单例维度、解码温度和重排经度的过程。（c）与独立解码结果比较坐标、掩膜和温度，并比较3次输出文件的摘要。

**Fig. 3 Standardization and independent verification of OISST V2.1 sea surface temperature.** (a) Global sea surface temperature on 25 February 2022. (b) Extraction of the single depth and time slices, temperature decoding and longitude reordering. (c) Comparison of coordinates, masks and temperatures with independently decoded values, and comparison of file digests across three runs.

### 4.2 两种分发方式下的首次读取时间

缓存预热后，我们通过本机的HTTP服务分别下载高程和叶面积指数数据。在两个系统上，直接下载NetCDF文件都比下载压缩包更早读到第一个数值（图4）。环境A中，ELEV的中位时间由40.503 ms降至20.929 ms，LAI由222.297 ms降至38.100 ms，分别缩短48.3%和82.9%。环境B中，ELEV由8.212 ms降至3.808 ms，LAI由86.414 ms降至26.597 ms，分别缩短53.6%和69.2%。80次测量中，最终读取的NetCDF文件的SHA-256均与原文件一致。

两种方式的用时差异主要来自解包。环境A和B中，LAI的解包时间中位数分别为186.2和66.4 ms，ELEV分别为21.5和4.3 ms。与直接传输NetCDF文件相比，外层压缩使ELEV和LAI的传输量分别减少6.43%和2.16%。与同时保留压缩包和解包后文件相比，直接分发两类数据所需的本地存储空间分别减少约48%和49%。

![图4 两种分发方式下从请求到首次读取的时间](overleaf/figures/Figure3.png)

**图4 两种分发方式下从请求到首次读取的时间** （a）高程（ELEV）。（b）叶面积指数（LAI）。环境A和B分别为Windows和macOS。空心圆表示各组合的10次测量，柱高和误差线分别表示中位数及其95% Bootstrap置信区间。百分比表示直接分发相对于外层归档的中位时间降幅。

**Fig. 4 Time from request to first read for two distribution methods.** (a) Elevation (ELEV). (b) Leaf area index (LAI). Environments A and B used Windows and macOS, respectively. Open circles show the ten measurements per combination. Bars and error bars indicate the median and its 95% bootstrap confidence interval. Percentages show the reduction in median time relative to delivery in a `tar.gz` archive.

### 4.3 目录修订与不同网络条件下的文件获取

ERA5降水文件的单位属性由`mm`改为`m`后，服务器保留了原文件，目录中原有的标签`PPT_ERA5_1X_1H_2020_V1`则指向以`V1_R1.nc`结尾的修订文件。更新本地目录后，使用原有程序和标签即可下载修订文件，其字节数和SHA-256均与新目录的记录相符。再次读取时，程序直接使用本地已有的文件，无需重复下载。

在两个系统的130次受控测试中，Collector均按预设条件选择镜像或复用本地文件。首个镜像无法访问时，程序能从可用的备用镜像获取文件。若所有镜像均无法提供符合记录的文件，原有文件的SHA-256摘要保持不变。

在中科大校内，4个数据集通过机构FTP和Zenodo下载共24次，文件大小和SHA-256摘要均与数据库记录一致。以4.21 MB的`CH_20X_1Y_V1`文件为例，两个镜像的下载时间中位数分别为0.244和14.092 s。

在两个校外网络中，机构FTP连接均超时。Windows环境下，Zenodo的超时时限从20 s延长到300 s后，12次下载中成功的次数由3次增至12次。macOS环境下，默认设置无法解析Zenodo域名，指定解析地址并将超时时限从60 s延长到240 s后，12次下载均通过校验（补充材料S6）。

### 4.4 陆面参数和气象驱动的集合读取结果

输入US-NR1站点的经纬度后，程序从14类陆面数据中读取并整理出34个字段，包括覆盖全年366日的季节参数以及4个土壤层和17个植物功能型的相关信息。其中，高程、陆地掩膜和叶面积指数与分别读取各数据集的结果一致。撒哈拉格点的陆地掩膜虽然为1，叶面积指数却是缺失值。因此，程序把它作为非植被格点处理，没有返回植被参数字典。

US-NR1所在格点的8个ERA5气象变量各有8784个逐小时值，全年无缺失。与分别读取各文件的结果相比，8个变量的最大绝对差均为0。按站点经度计算，地方平太阳时相对协调世界时的偏移为−7.0364 h，集合返回的FDOY与独立计算结果逐小时一致。8个气象变量和时间轴经模式接口整理后，形成Emerald所需的16个驱动字段。

该格点2020年累计降水量为0.496409 m，即496.409 mm。依据ERA5逐小时累计降水的定义[8]，本次修订只更正了单位属性，修订前后8784个逐小时值均保持不变。将降水量换算为模式所需的摩尔通量后，Emerald完成了初始化和首个时间步（60 s）的计算，所检查的大气和土壤状态变量均为有限值。

### 4.5 跨系统与跨语言的一致性

Windows、macOS和Linux均通过了配置检查、标准化处理、目录管理和读取测试。用同一组合成数据驱动Emerald模式时，3个系统上初始化和第一个时间步结束时的模式状态也都符合预期（补充材料S5）。

6种语言按网址或标签下载的文件均与参考文件逐字节一致。按标签下载时，若首个镜像无法访问，程序可从备用镜像获取同一文件。当文件大小或SHA-256摘要与记录不符时，各接口均报告错误并保留原文件。

## 5 讨论

### 5.1 数据独立更新与历史试验复现

在v0.2中，下载地址随软件包一起发布[2]。如果数据迁移到另一台服务器，即使文件内容没有变化，使用者也需要更新软件包。将数据库文件独立维护后，数据提供方只需修改相应的地址，研究人员更新本地目录后仍可沿用原来的程序。一个文件有多个下载地址时，登记前核对各地址所提供的文件，便可避免研究人员因选用不同的镜像而取到不同版本的数据。

同一标签也可以指向修订后的文件。以ERA5降水数据为例，保留标签使原有程序能直接获取修订版，但仅凭标签已无法区分修订前后的文件。为复现以往的试验，研究人员可将所用的数据标签、当时的数据库文件和文件摘要与模式代码及参数一并保存。这样既能查到当时的下载地址，也能核对重新获取的文件是否与原文件一致。

### 5.2 数据获取时间与文件完整性

外层压缩减少了传输量，但只有传输时节省的时间超过解包用时，研究人员才能更早读到数据。以环境B中的LAI为例，直接传输NetCDF文件和传输压缩包的用时中位数分别为24.4和16.8 ms，而解包用时的中位数为66.4 ms。因此，在本机传输条件下，直接分发更快。公网带宽较低时，减小传输量带来的时间收益也会随之增加。

机构FTP在中科大校内访问较快，校外连接超时时，Zenodo也为研究人员提供了获取同一文件的途径。文件大小和摘要可以用来核对不同镜像提供的文件是否一致。文件中变量的物理含义则需要对照源数据判断。例如，ERA5降水文件的数值虽未改变，若沿用修订前的单位，换算得到的降水通量就会有误。

### 5.3 多源数据在陆面模式中的应用

即使针对同一个站点，陆面参数和气象驱动所代表的空间范围也可能不同。以US-NR1为例，集合读取按站点经纬度分别选取各数据集中的相应格点。其中，气象驱动取自分辨率为1°的ERA5数据，而计算地方平太阳时采用的是站点本身的经度。这样既保留了原有气象数据的空间分辨率，又可以按站点位置计算太阳高度角。在将模拟结果与站点观测资料进行比较时，仍需考虑格点平均状况与站点局地条件的差异。

即使使用同一份气象数据，不同模式所需的单位和时间尺度也可能不同。以ERA5逐小时降水为例，数据文件给出一小时内的累计水层厚度，Emerald需要的是单位时间、单位面积上的降水摩尔量。将这一步换算放在模式接口中，其他模式就可以按各自的要求使用同一份数据。本例验证了全年驱动数据的读取及模式初始化和首步计算。评价水、碳通量的季节变化还需将连续模拟结果与站点观测资料比较。

### 5.4 与地学数据平台的衔接

Google Earth Engine支持在云端访问和计算遥感数据[1]，地球系统数据立方体为多变量时空联合分析提供了统一的数据组织方式[9]。在本地运行地球系统模式时，研究人员还需将不同来源的数据整理为模式所需的参数和驱动。GriddingMachine将这些常用的读取和组合方法写成可复用的Julia函数[10]，使研究人员能在模式程序中按年份和位置直接调用。

地学数据共享依赖统一的分类和目录描述[11]。Pooch提供科研文件的获取与缓存工具[12]，STAC为时空资产提供标准化的目录描述[13]。对于陆面模式，同一站点所需的土壤、植被和气象数据往往分散在不同文件中。GriddingMachine通过数据标签将文件与集合中的变量对应起来，使研究人员更换站点或年份时，仍能沿用同一套格点选取和时间序列整理方法。

保存数据来源、处理方法及相应的软件版本，便于其他团队了解数据的生成过程[14,15]。以OISST为例，只要源文件的结构和变量约定不变，处理新一期数据时就可以沿用已有的经度重排和有效范围检查方法。仅从温度的取值范围很难判断经度是否排对了。将处理后的海表温度分布与海陆轮廓相对照，就容易发现经度重排时可能出现的位置偏差。今后可进一步共享不同数据源的处理配置，并根据不同模式的输入要求扩充数据集合。

通量站的气象观测和通量资料经质量控制和缺测填补后，可用于陆面模式的驱动和评价[16]。已有研究还整理了站点周围的土壤和植被属性[17]。以US-NR1为例，研究人员可以按站点经纬度提取网格数据，再结合站点资料判断所在格点的植被类型和叶面积指数能否代表观测区的实际状况。

## 6 结论

新版GriddingMachine（v0.5）将数据库文件和数据文件与软件分开维护。数据提供方可以沿用同一份YAML配置处理同类数据，在图形用户界面中查看处理结果，核对公开文件后再将下载地址和校验信息登记到数据库中。研究人员既可以按标签获取单个文件，也可以按年份和位置直接读取多源数据集合。新增数据或修订文件时，只要数据符合原有的读取约定，研究人员更新本地数据库文件后即可继续使用原来的程序。

OISST经度重排后，海表温度和缺失值分布与独立解码结果逐点一致。对于已压缩的高程和叶面积指数数据，我们在Windows和macOS上预热缓存后，通过本机HTTP服务比较了两种分发方式。与下载压缩包相比，直接下载NetCDF文件将首次读取用时的中位数缩短了48.3%～82.9%。除Julia外，Matlab、Octave、Python、R、C和Fortran也支持按数据标签自动下载文件。

在US-NR1站点，集合读取将14类陆面数据整理为34个参数字段，8类ERA5气象驱动的全年逐小时值与分别读取各文件的结果一致。利用这些输入，Emerald完成了初始化和首个时间步的计算。研究人员可将格点选取和时间序列整理等共用步骤交给集合接口，再根据各自模式的要求调整字段和单位。

## 数据和代码可用性声明

本文验证所用的GriddingMachine访问软件（https://github.com/CliMA/GriddingMachine.jl）、数据处理程序（https://github.com/jhOo1/GriddingMachineDatasets）及Emerald接口环境（https://github.com/jhOo1/Emerald-paper）分别维护。本文介绍的Cartographer和Curator已并入GriddingMachine，图形用户界面与主程序一同维护（https://git.ustc.edu.cn/emerald/griddingmachine）。实验脚本、参考数据说明和结果记录见研究材料仓库（https://github.com/jhOo1/GriddingMachine_Reaserach）。补充材料S1、S6和S7分别列出模式输入、镜像访问及数据修订记录，S8列出各项验证对应的代码版本和文件位置。

## 作者贡献

姜皓：概念设计、方法设计、软件、数据整理、初稿撰写。陶善飞：论文审阅与修改。王玉杰：概念设计、软件、数据整理、研究指导、项目管理、论文审阅与修改。

## 参考文献

[1] GORELICK N, HANCHER M, DIXON M, et al. Google Earth Engine: Planetary-scale geospatial analysis for everyone[J]. Remote Sensing of Environment, 2017, 202: 18-27. DOI: 10.1016/j.rse.2017.06.031.

[2] WANG Y, KÖHLER P, BRAGHIERE R K, et al. GriddingMachine, a database and software for Earth system modeling at global and regional scales[J]. Scientific Data, 2022, 9: 258. DOI: 10.1038/s41597-022-01346-x.

[3] MEDLYN B E, DUURSMA R A, EAMUS D, et al. Reconciling the optimal and empirical approaches to modelling stomatal conductance[J]. Global Change Biology, 2011, 17(6): 2134-2144. DOI: 10.1111/j.1365-2486.2010.02375.x.

[4] LIN Y S, MEDLYN B E, DUURSMA R A, et al. Optimal stomatal behaviour around the world[J]. Nature Climate Change, 2015, 5: 459-464. DOI: 10.1038/nclimate2550.

[5] WALKER A P, BECKERMAN A P, GU L, et al. The relationship of leaf photosynthetic traits—Vcmax and Jmax—to leaf nitrogen, leaf phosphorus, and specific leaf area: A meta-analysis and modeling study[J]. Ecology and Evolution, 2014, 4(16): 3218-3235. DOI: 10.1002/ece3.1173.

[6] HERSBACH H, BELL B, BERRISFORD P, et al. The ERA5 global reanalysis[J]. Quarterly Journal of the Royal Meteorological Society, 2020, 146(730): 1999-2049. DOI: 10.1002/qj.3803.

[7] HUANG B, LIU C, BANZON V, et al. Improvements of the Daily Optimum Interpolation Sea Surface Temperature (DOISST) Version 2.1[J]. Journal of Climate, 2021, 34(8): 2923-2939. DOI: 10.1175/JCLI-D-20-0166.1.

[8] COPERNICUS CLIMATE CHANGE SERVICE. Conversion table for accumulated variables (total precipitation/fluxes)[EB/OL]. [2026-09-26]. https://confluence.ecmwf.int/pages/viewpage.action?pageId=197702790.

[9] MAHECHA M D, GANS F, BRANDT G, et al. Earth system data cubes unravel global multivariate dynamics[J]. Earth System Dynamics, 2020, 11: 201-234. DOI: 10.5194/esd-11-201-2020.

[10] BEZANSON J, EDELMAN A, KARPINSKI S, et al. Julia: A fresh approach to numerical computing[J]. SIAM Review, 2017, 59(1): 65-98. DOI: 10.1137/141000671.

[11] 王卷乐, 林海, 冉盈盈, 等. 面向数据共享的地球系统科学数据分类探讨[J]. 地球科学进展, 2014, 29(2): 265-274. DOI: 10.11867/j.issn.1001-8166.2014.02.0265. [WANG Juanle, LIN Hai, RAN Yingying, et al. A study of Earth System Science data classification for data sharing[J]. Advances in Earth Science, 2014, 29(2): 265-274.]

[12] UIEDA L, SOLER S R, RAMPIN R, et al. Pooch: A friend to fetch your data files[J]. Journal of Open Source Software, 2020, 5(45): 1943. DOI: 10.21105/joss.01943.

[13] OPEN GEOSPATIAL CONSORTIUM. SpatioTemporal Asset Catalog (STAC) Community Standard, Version 1.1.0[S/OL]. OGC 25-004, 2025 [2026-09-26]. https://www.ogc.org/standards/stac/.

[14] SMITH A M, KATZ D S, NIEMEYER K E, et al. Software citation principles[J]. PeerJ Computer Science, 2016, 2: e86. DOI: 10.7717/peerj-cs.86.

[15] LIN D, CRABTREE J, DILLO I, et al. The TRUST Principles for digital repositories[J]. Scientific Data, 2020, 7: 144. DOI: 10.1038/s41597-020-0486-7.

[16] UKKOLA A M, ABRAMOWITZ G, DE KAUWE M G. A flux tower dataset tailored for land model evaluation[J]. Earth System Science Data, 2022, 14: 449-461. DOI: 10.5194/essd-14-449-2022.

[17] SHI J, YUAN H, LIN W, et al. A flux tower site attribute dataset intended for land surface modeling[J]. Earth System Science Data, 2025, 17: 117-134. DOI: 10.5194/essd-17-117-2025.
