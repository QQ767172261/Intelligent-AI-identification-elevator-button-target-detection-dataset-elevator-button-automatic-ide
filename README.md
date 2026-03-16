# 电梯按钮目标检测数据集简介
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f5b1b88fb118406897b94077ef08782f.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e376d9d0ffbe4bb4a3e9ecc7f4e08440.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f65966ef1eff423bb53d3b1f5eddd1f0.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ab21fa085c7f42e8bbec845359c48855.png)

# 类别

```clike
钥匙孔
led
发光二极管
light
光
open
打开
overloaded
过载的
s
s1
s2
sG
sL
sP
speaker
扬声器
stop
停止
switch
开关
text
文本
text_INUSE
文本正使用中
text_LL1R
text_LL2R
文本_LL2R
text_MEZZ
中层文本
text_Mez
文本_Mez
text_attendant
文本助手
text_call cancel
呼叫取消文本
text_call lift
呼叫电梯
text_car here
文本车在此处
text_delay
文本延迟
text_door ext
门外部文本
text_doordelay
门延迟文本
text_help
文本帮助
text_homing
归位文本
text_in use
正在使用中
text_intercom
文本对讲机
text_lobby
大堂文本
text_nostop
无间断文本
text_plaza
文本广场
text_push
文本推送
unknown
未知
up
向上
updown
上下
-
-1
-1M
-2
-3
-4
0
1
1.5
10
11
12
12A
13
14
15
16
17
18
19
1A
1E
1R
1U
2
2.5
20
21
22
23
24
25
26
27
28
29
2A
2M
2R
2U
3
3.5
30
31
32
33
34
35
36
37
38
39
3A
3F
3M
4
40
41
42
43
44
45
46
47
48
49
4A
4B
5
50
51
52
53
55
56
57
58
59
5P
6
60
61
62
63
65
7
8
9
A
B
B1
B2
B3
B4
B5
B6
BC
BR
C
```

## 一、数据集核心信息表

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/2498374bd21d4679bebeed03aab7f79c.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ce48b9a127fd4860a7a877c6d0ff2b3d.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/a854aa0384114accbaeb45d904c65184.png)


| 信息类别    | 具体内容                                                          |
| ------- | ------------------------------------------------------------- |
| 数据集类别   | 目标检测类，聚焦电梯按钮识别，包含 205 个细分类别，如数字（0-65）、字母（A、B 等）、特殊标识（1A、2M 等） |
| 数据数量    | 包含 2019 张图像，涵盖不同样式、场景下的电梯按钮，可支撑模型训练与测试需求                      |
| 格式种类    | 以图像格式为主，搭配对应的标注信息，便于目标检测模型读取、学习按钮特征                           |
| 最重要应用价值 | 为电梯相关智能系统开发提供数据支撑，如电梯自动呼叫、残障人士辅助操作、电梯故障智能诊断等场景                |

## 二、数据集类别关键信息

该数据集专门针对电梯按钮打造，细分出 205 个类别，覆盖日常电梯中常见的各类按钮标识。从基础数字按钮到带字母、特殊符号的按钮均有收录，能全面满足模型对不同电梯按钮形态的识别学习需求，适配多种品牌、型号的电梯场景。

## 三、数据集数量关键信息

数据集包含 2019 张图像，数量规模适中，既避免了数据量过少导致模型训练不充分的问题，也不会因数据冗余增加处理成本。这些图像涵盖不同光照、角度下的电梯按钮，能让训练出的模型在实际应用中更具适应性，提升识别稳定性。

