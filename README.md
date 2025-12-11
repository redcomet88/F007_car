# F007_car

> 学长的微信：mmdsj186011  【开发不易、源码有偿、谢谢理解】
> 学长的微信：mmdsj186011  【开发不易、源码有偿、谢谢理解】

F007 Vue+Flask最帅汽车推荐大数据可视化平台python爬虫 mysql 前后端分离


编号：F007

✅  推荐：两种协同过滤算法，卡片式展示车型信息、懂车分雷达图、车型优缺点；
✅  爬虫爬取2026年全新汽车🚘数据
✅  汽车库： 响应式模糊搜索车型；
✅  数据分析： 多种echarts图形分析汽车数据（水滴图、折线图、柱状图、饼图等）；
✅  词云： 对爬取的汽车优点+缺点做两个词云；评分分析： 显示评分与车价格的散点图；
✅  设置：修改用户信息、百度AI OCR身份证识别；
✅  注册与登录；

## 视频

[video(video-4JKPPY75-1755135017918)(type-bilibili)(url-https://player.bilibili.com/player.html?aid=113219179906382)(image-https://i-blog.csdnimg.cn/img_convert/a4873ad2a7bc80c34896d45e87eff7af.jpeg)(title-F007 Vue+Flask最帅汽车推荐大数据可视化平台python爬虫 mysql 一体化系统源码+前后端分离图像识别)]

## 1 系统功能

- 爬虫：爬取汽车车型价格评分等信息，存储到mysql数据库；
- 注册与登录 ： 赛博朋克风登录注册页面；
- 推荐：两种协同过滤算法，卡片式展示车型信息、懂车分雷达图、车型优缺点；
- 汽车库： 响应式模糊搜索车型（新增debounce函数优化体验）；
- 数据分析： 多种echarts图形分析汽车数据；
- 词云： 对爬取的汽车优缺点做两个词云；
- 评分分析： 显示评分与车价格的散点图；
- 设置：修改用户信息、百度AI身份证识别 、支付宝沙箱支付模拟支付充值；

## 2 系统亮点 ⭐

- 实现的分析图：懂车分（雷达图）、数据大屏、评分散点图、词云、多种折线图、饼图、环图等；
- 推荐算法： 两种协同过滤推荐算法使用。 【User Based & Item Based】；
- 实名认证功能：通过使用百度AI-ORC识别身份证实现 【python实现】；
- 自适应移动端；
- 界面主题可修改，配置化批量修改配色；

## 3 架构功能图

- 架构图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4165802f0f014f72b2a908ad3fd99f21.png)
- 功能模块图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/369e2df738ee4561b565259ca22279d2.png)
- 词云的逻辑
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/f668ecd745e04a40b3922173b80bc2ed.png)
- 文档介绍
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/93b18945539d4ac184c4785340e0f5c8.png)
## 4 功能展示
### 双推荐算法
通过usercf+itemcf实现两种协同过滤推荐算法
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/fdcac86576b547ba89ab39ba1879c41a.png)
### 汽车库  / 汽车搜索
输入关键词“小米”进行搜索
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/982c5c738dbd47ab873692f95f42ca13.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/03c34ad515404647ad06c327d8f94668.png)

### 汽车详情
可以通过雷达图查看汽车的各个维度的评分
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6007d2576f1043ba90a5dc9c1fd15dc3.png)
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/ac077af5c59c442aa34a714c3d5583cd.png)
### 数据大屏
用echarts实现的数据分析大屏，结合滚动数字、环形图、折线图、饼图等各种图形，中间是一个水地图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/84c7d8d2108f4c7397ac9cbb68f357fa.png)

下方是可以滚动的柱状图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/341aaf6d7ef142ea972115df9dc7c4be.png)
### 数据分析
实现词云分析，针对汽车的优缺点分别实现优点和缺点两个词云图
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/578875accd804b63b82f2bd35fcadd31.png)

实现散点图分析，分析汽车的价格和评分之间的关系
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/cd96fafaa5dc4ad29a44b01d227289c0.png)

### 登录和注册
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9b9b1b441c0c49a7a2bb3789c73f16bd.png)
### 个人设置
修改用户头像、个人信息等
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b5fd94e091f841a09770c3607983a399.png)


```cpp
class UserBasedCF():
    # 初始化相关参数
    def __init__(self):
        # 找到与目标用户兴趣相似的4个用户，为其推荐4的车
        self.n_sim_user = 8
        self.n_rec_car = 4

        # 将数据集划分为训练集和测试集
        self.trainSet = {}
        self.testSet = {}

        # 用户相似度矩阵
        self.user_sim_matrix = {}
        self.car_count = 0

        print('Similar user number = %d' % self.n_sim_user)
        print('Recommneded movie number = %d' % self.n_rec_car)


    # 读文件得到“用户-汽车”数据
    def get_dataset(self, pivot=0.75):
        trainSet_len = 0
        testSet_len = 0
        cursor = cnn.cursor()
        sql = ' select * from tb_rate'
        cursor.execute(sql)
        for item in cursor.fetchall():
            user, movie, rating = item[1:]
            if random.random() < pivot:
                self.trainSet.setdefault(user, {})
                self.trainSet[user][movie] = rating
                trainSet_len += 1
            else:
                self.testSet.setdefault(user, {})
                self.testSet[user][movie] = rating
                testSet_len += 1
        print('Split trainingSet and testSet success!')
        print('TrainSet = %s' % trainSet_len)
        print('TestSet = %s' % testSet_len)
        cursor.close()

    # 读文件，返回文件的每一行
    def load_file(self, filename):
        with open(filename, 'r') as f:
            for i, line in enumerate(f):
                if i == 0:  # 去掉文件第一行的title
                    continue
                yield line.strip('\r\n')
        print('Load %s success!' % filename)

```

## 5 开发环境和关键技术

- 服务端技术：Flask 、百度AI识别、SQLAlchemy、MarshMallow、Blueprint  等
- 前端技术：Vue  、Echarts 、Axios、Vuex、WordCloud 等
- 爬虫技术： requests 等
- 数据库：MySQL 
- 开发语言： Python 3.8  Vue 2.6
- 集成开发环境： PyCharm-2024 WebStorm-2024  Windows-11  Node-16
