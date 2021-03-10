stl: standard template library

- vector and list  
区别是什么呢? 参照这篇文章: <https://thispointer.com/difference-between-vector-and-list-in-c/>
  - vector是连续内存存储, list不是
  - list在插入删除时效率更高, vector效率低, 因为vector是连续内存存储, 插入删除时需要挪动相邻元素
  - 读取元素vector效率更高
  - 因为这种特性, 我们在做算法时用vector更合适, 而且vector也提供了sort等接口