## hive 升级spark不兼容情况
### 1. 函数定义不一致
#### 1.1 hive bug
1. 日期问题 https://github.com/cloudnativecube/octopus/issues/9#issuecomment-739762776
2. stddev_samp https://github.com/cloudnativecube/octopus/issues/8#issuecomment-739778044    
#### 1.2 函数定义不一致
1. https://github.com/cloudnativecube/octopus/issues/8#issuecomment-742206890
### 2. 除法定义升级
1. https://github.com/cloudnativecube/octopus/issues/9#issuecomment-739853813
### 3. spark 隐式把常量浮点数转成decimal
1. https://github.com/cloudnativecube/octopus/issues/7#issuecomment-742944450
### 4. spark bugs【需要注意spark-sql 语法】
1. 缺少必要的alias: https://github.com/cloudnativecube/octopus/issues/10#issuecomment-739800170
2. spark bugs: https://github.com/cloudnativecube/octopus/issues/14

## 校验程序
### 增加对double 类型的支持
    实现方法参考：https://github.com/cloudnativecube/octopus/issues/7#issuecomment-742441211


