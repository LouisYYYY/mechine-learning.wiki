### 分类方法
机器学习的算法进行分类的时候，一般是根据是否有监督分为：无监督学习，有监督学习，半监督学习。有时候会再加上强化学习(Reinforcement learning)。
但是，根据算法的原理，还有另一种分类方法。即：

如果算法对整个训练数据集并没有训练得到一个整体的模型，这样，对于每一个新的测试数据点，都需要根据该点和训练数据集来对目标函数进行预测，叫做lazy method。叫lazy的原因是因为他是“被动的”等待新的测试数据到来，才开始对其进行预测，而不是早早的根据训练数据集把模型建好，对与新的测试数据，只需要往模型中代入就可以得到结果了。后一种先算好模型再进行预测的算法叫做eager method。
### 二 典型算法
lazy method的典型算法是KNN, LWR(locally weighted regression, LWR可以看作是KNN中将邻域概念进行推广), Case-based reasoning（这个算法还不太懂？）；eager method算法则多了，除了lazy method中提到的三种算法之外，几乎所有的机器学习算法都可以认为是eager method，比如linear regression, logistic regression, ANN, SVM, decision tree, relation rule, etc., 因为他们都是根据训练数据集建立好模型从而对新数据进行预测的。其中，RBF(radial basis function networks)算是一种其中比较特殊的一种（特殊在哪里稍后讲）。

### KNN
![](https://images0.cnblogs.com/blog2015/771535/201508/041623504236939.jpg)
K的值是范围内除去预期判别变量的其他变量的个数，图中表示k=3的时候，有两个红三角和一个绿色。
绿色圆要被决定赋予哪个类，是红色三角形还是蓝色四方形？如果K=3，由于红色三角形所占比例为2/3，绿色圆将被赋予红色三角形那个类，如果K=5，由于蓝色四方形比例为3/5，因此绿色圆被赋予蓝色四方形类。

KNN.py
#coding:utf-8

from numpy import *
import operator

##给出训练数据以及对应的类别
def createDataSet():
    group = array([[1.0,2.0],[1.2,0.1],[0.1,1.4],[0.3,3.5]])
    labels = ['A','A','B','B']
    return group,labels

###通过KNN进行分类
def classify(input,dataSe t,label,k):
    dataSize = dataSet.shape[0]
    ####计算欧式距离
    diff = tile(input,(dataSize,1)) - dataSet
    sqdiff = diff ** 2
    squareDist = sum(sqdiff,axis = 1)###行向量分别相加，从而得到新的一个行向量
    dist = squareDist ** 0.5
    
    ##对距离进行排序
    sortedDistIndex = argsort(dist)##argsort()根据元素的值从大到小对元素进行排序，返回下标

    classCount={}
    for i in range(k):
        voteLabel = label[sortedDistIndex[i]]
        ###对选取的K个样本所属的类别个数进行统计
        classCount[voteLabel] = classCount.get(voteLabel,0) + 1
    ###选取出现的类别次数最多的类别
    maxCount = 0
    for key,value in classCount.items():
        if value > maxCount:
            maxCount = value
            classes = key

    return classes    



[input]

#-*-coding:utf-8 -*-
import sys
sys.path.append("...文件路径...")
import KNN
from numpy import *
dataSet,labels = KNN.createDataSet()
input = array([1.1,0.3])
K = 3
output = KNN.classify(input,dataSet,labels,K)
print("测试数据为:",input,"分类结果为：",output)