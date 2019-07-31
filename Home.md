# Welcome to the officeexport-java wiki!# 

**officeexprot** 是一个极简的word、excel模板动态导出库。
基于Apache FreeMarker，遵从模板 + 数据模型 = 输出的理念， 通过极简API实现javaBean即数据源，模板即样式的Word、Excel导出，主要实现以下功能：
* 基本文本的输出，文本占位符样式即输出文本样式。
* 文本行、表格行单行或多行的遍历输出，并能够进行循环嵌套。
* 提供数据处理的插件，通过添加处理器可定制任意输出值，例如：特定项的日期、数字等文本格式转换
* 图片保留样式的输出。

