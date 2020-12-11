# 基于tpcds测试汇总
## hive 升级spark不兼容情况
* 函数定义不一致
   1. hive bugs
      1. 日期加操作 https://github.com/cloudnativecube/octopus/issues/8#issuecomment-739778044
      2. stddev_samp https://github.com/cloudnativecube/octopus/issues/9#issuecomment-739762776
   2. 函数定义不一致
        https://github.com/cloudnativecube/octopus/issues/8#issuecomment-742206890
* 四则运算方式定义不一致
   https://github.com/cloudnativecube/octopus/issues/9#issuecomment-739853813
* spark 隐式把常量浮点数转成double
   https://github.com/cloudnativecube/octopus/issues/7#issuecomment-742944450
* spark bugs【需要注意spark-sql 语法】
   1. 缺少必要的alias   
       https://github.com/cloudnativecube/octopus/issues/10#issuecomment-739800170
   1. spark bugs
        https://github.com/cloudnativecube/octopus/issues/14

## 校验程序
1. 增加对double 类型的支持

    实现方法： https://github.com/cloudnativecube/octopus/issues/7#issuecomment-742441211



