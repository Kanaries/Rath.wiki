# Tutorial: 使用Rath快速获取数据洞察

Rath是一款增强分析型数据可视化分析工具，只需导入数据源，Rath就会帮助你自动化的完成常见的分析任务并把存在有趣洞察数据的通过可视化展示出来。<br />
<br />如果你熟悉tableau，powerBI等可视化分析工具，那么Rath实际上是帮助你完成了在庞大的数据集中筛选有意义的可视化图表的工作，甚至会帮你找到不同图表之间的关系，以及将同一场景的图表组合起来生成一张张报表。<br />
<br />传统的数据探索分析的过程需要做大量的尝试工作，由于分析人员并不能提前发现具有潜在洞察的字段，所以需要逐步尝试、搜索逐步定位。这一步依赖于分析人员具备充分的领域知识、数据分析能力、甚至是一些可视化分析的技巧。Rath会帮助你降低这一步的使用门槛，帮助你去自动化的进行统计分析与交互式可视化设计的工作，让你更专注在解读、理解、提出假设并验证等更有意义的活动上。这一优势会在数据集更加复杂、对领域理解更加深入的场景下会更加凸显出来。<br />
<br />如Kaggle上的Kelper望远镜的数据集，如果缺少专业的领域知识，在做分析时会非常困难。<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1579004723810-e3aceef7-511b-42fe-a7b9-5bb123ba99af.png#align=left&display=inline&height=470&margin=%5Bobject%20Object%5D&name=image.png&originHeight=939&originWidth=1492&size=526307&status=done&style=none&width=746)<br />如图所示，使用tableau等便利的可视化探索工具也难以下手，很多的维度或度量组合很难发现明显的具有统计性结论的视图。<br />
<br />借助Rath的自动化分析能力，则可以帮你快速生成在统计上有潜在结论的可视化(强相关、趋势、异常等)。<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1579004222725-d5f4c9ca-adc9-4ee5-b692-8534a2cf1933.png#align=left&display=inline&height=720&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1440&originWidth=2486&size=583676&status=done&style=none&width=1243)<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1579004284632-8aab2140-fa86-46ca-9d62-f56c85a644bf.png#align=left&display=inline&height=653&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1306&originWidth=2404&size=440259&status=done&style=none&width=1202)<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1579004829990-902b1315-3ae5-4a78-96bd-2e7bf709dc66.png#align=left&display=inline&height=777&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1554&originWidth=2528&size=589748&status=done&style=none&width=1264)<br />

<iframe src="https://player.bilibili.com/player.html?aid=82089992" frameborder="no" allowfullscreen="true"></iframe>

<br />

### 数据源导入
首先，在Rath中上传你想要分析的数据集(目前支持csv, json格式的数据)：<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578540681334-b33d91ff-63e8-4373-adc6-8909331f12e5.png#align=left&display=inline&height=663&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1326&originWidth=2820&size=471958&status=done&style=none&width=1410)<br />
<br />完成上传后，可以点击配置按钮，调整自己对字段的理解（哪些字段是维度/自变量，哪些字段是度量/因变量），Rath会帮你对大多数字段的类型进行推断，所以你只需要进行大致的检查并调整你觉得推断不合理的字段即可。<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578540831611-6ca66703-2f6a-4ee5-a066-4e8fd016d59b.png#align=left&display=inline&height=936&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1872&originWidth=3358&size=821504&status=done&style=none&width=1679)<br />
<br />在数据源配置界面，你也可以调整数据清洗的策略，甚至进行数据采样和字段加工。<br />
<br />

### 数据分析与算法可视化
完成数据源导入后，点击 `extract insights`按钮。系统会自动跳转到notebook页面(旧)。如果你不是很关心分析的过程和一些参数的控制，也可以直接跳转到Explore或者dashboard界面。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541076340-6330c90f-4786-456b-b5fd-96b149f3ffd8.png#align=left&display=inline&height=930&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1860&originWidth=3272&size=1082517&status=done&style=none&width=1636)<br />
<br />
<br />

### 洞察结果展示与可视化推荐
Explore页面会展示所有系统推荐的可视化图表。你可以在这里一张一张的进行浏览。系统推荐的图表是按照推荐的优先级排好序的，所以页面越靠前的图表相应的推荐度就越高。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541112999-09d08e5b-4904-4ac2-b73f-617def471521.png#align=left&display=inline&height=242&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1440&originWidth=3198&size=466436&status=done&style=none&width=537)<br />

#### 基于你感兴趣的图表进行联想
当你发现你感性趣的图表时，可以点击联想按钮(小灯泡)，rath会帮助你找到和这张可视化内容相关联的可视化帮助你进行更详细的分析。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541276818-8fd35080-d567-440e-be6a-faa079fa5b0a.png#align=left&display=inline&height=921&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1842&originWidth=2824&size=791392&status=done&style=none&width=1412)<br />
<br />
<br />当你对某张推荐的图表感兴趣时，可以跳转到该图表的页面，以便于后续基于该图表再次进行联想<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541333706-dddf080a-822f-4bda-a4b0-1f2ffeaa8594.png#align=left&display=inline&height=941&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1882&originWidth=2926&size=1008975&status=done&style=none&width=1463)<br />下图所示的就是点击跳转后，主图表会跳转到你刚刚感性趣的那张图表的页面。后续如果继续点击联想按钮，可以基于当前图表继续联想。<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541351269-72b599d1-0294-4b1e-aff5-3feb3e892e57.png#align=left&display=inline&height=228&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1408&originWidth=2820&size=849658&status=done&style=none&width=456)<br />新的联想结果<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541431252-6bc32e54-2492-4b0d-b9be-bbb39c667da3.png#align=left&display=inline&height=222&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1212&originWidth=2692&size=908079&status=done&style=none&width=492)<br />
<br />如果你有明确的目的，更关心某一些特定的维度或指标，你可以使用rath的搜索功能，直接搜索你关心的信息：<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578542957784-c48ab378-74ae-4aaf-9cf7-47f4f7e3ceb3.png#align=left&display=inline&height=418&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1634&originWidth=2746&size=682714&status=done&style=none&width=702)<br />

### 新功能：多种洞察类型发现
Rath现在使你可以发现更具体的洞察类型、如异常、趋势、群簇等（目前位于dev页面）。<br />
<br />如下图，Rath会告诉你被推荐的视图具体是因为什么被推荐出来的，其会说明各种洞察类型的显著性、并在必要时提供更详细的信息(如具体的异常点是谁)。<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1589858350181-045577cd-1204-4744-93de-1c0798674102.png#align=left&display=inline&height=1534&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1534&originWidth=1830&size=937113&status=done&style=none&width=1830)<br />

### 直接生成交互式报表/看板
如果你想一次性对数据集有一个更全面的了解，可以前往dashboard页面，点击dashboard生成按钮，系统会帮助你直接生成若干张可视化报表！<br />
<br />![image.png](https://cdn.nlark.com/yuque/0/2020/png/171008/1578541546204-f18b97ae-9394-404c-bd45-f990afeb1fc9.png#align=left&display=inline&height=859&margin=%5Bobject%20Object%5D&name=image.png&originHeight=1718&originWidth=3138&size=1121337&status=done&style=none&width=1569)<br />
<br />得到报表后，点击某张图表右上角的use as filter按钮，即可开启联动功能<br />

[![Jan-09-2020 11-56-45.mp4 (6.78MB)](https://cdn.nlark.com/yuque/0/2020/jpeg/171008/1578542315059-8760093c-401f-4cb4-ada4-7dac9614b452.jpeg?x-oss-process=image/resize,h_450)](https://www.yuque.com/kanaries/hhxgzx/grbebf?_lake_card=%7B%22status%22%3A%22done%22%2C%22name%22%3A%22Jan-09-2020+11-56-45.mp4%22%2C%22size%22%3A7114013%2C%22percent%22%3A0%2C%22id%22%3A%22EIQHy%22%2C%22videoId%22%3A%22bc9cc79355c74615beb28b5d29c4fb98%22%2C%22coverUrl%22%3A%22https%3A%2F%2Fcdn.nlark.com%2Fyuque%2F0%2F2020%2Fjpeg%2F171008%2F1578542315059-8760093c-401f-4cb4-ada4-7dac9614b452.jpeg%22%2C%22aliyunVideoSrc%22%3Anull%2C%22taobaoVideoId%22%3A%22250567886036%22%2C%22uploaderId%22%3A171008%2C%22authKey%22%3A%22YXBwX2tleT04MDAwMDAwMTImYXV0aF9pbmZvPXsidGltZXN0YW1wRW5jcnlwdGVkIjoiM2FlNzgzNDQwNDU4ZDkyMjE4NjQxOTYyYWFiYzQ3ODIifSZkdXJhdGlvbj0mdGltZXN0YW1wPTE1NzkwMDM1MjE%3D%22%2C%22docUrl%22%3A%22https%3A%2F%2Fwww.yuque.com%2Fkanaries%2Fhhxgzx%2Fgrbebf%22%2C%22card%22%3A%22video%22%7D#EIQHy)
<br />

### 相关资源
尝试使用线上版分析一下分析数据吧：

- （阿里云OSS部署版）[https://ch-rath.oss-ap-northeast-1.aliyuncs.com/](https://ch-rath.oss-ap-northeast-1.aliyuncs.com/)
- （GitHub部署版）[https://kanaries.github.io/Rath/](https://kanaries.github.io/Rath/)


<br />桌面版下载：

- [Mac版](https://ch-resources.oss-cn-shanghai.aliyuncs.com/downloads/rath/Kanaries%20Rath-0.1.0.dmg)(旧)
- [Win版](https://ch-resources.oss-cn-shanghai.aliyuncs.com/downloads/rath/Kanaries%20Rath-0.1.0-win.zip)(旧)


<br />Github:  [https://github.com/Kanaries/Rath](https://github.com/Kanaries/Rath)<br />
<br />如果对Rath的技术实现感兴趣，可以参考[https://www.yuque.com/docs/share/8121ef16-13d5-482e-b020-f5817f8509ef?#](https://www.yuque.com/docs/share/8121ef16-13d5-482e-b020-f5817f8509ef?#)<br />

#### 还有谁在使用Rath
Rath的内核visual-insights现在正在被AVA使用，为AVA提供自动化的统计分析与洞察能力。[https://github.com/antvis/AVA](https://github.com/antvis/AVA)<br />
<br />_最新版可以关注dev分支。_
