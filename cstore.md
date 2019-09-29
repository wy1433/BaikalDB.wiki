# cstore
### 概述
BaikalStore默认采用行式存储，cstore为BaikalStore的engine模块提供了列存特性，可以设置 `FLAGS_rocks_column_based = true` 开启。
普遍的观点认为：