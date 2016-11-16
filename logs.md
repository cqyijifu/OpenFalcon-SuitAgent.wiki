# SuitAgent日志

- SuitAgent运行中的日志分为四种：  
  1、console（debug）  
  2、info  
  3、warn  
  4、error  
  每种日志均自动控制日志大小，每到5MB就自动进行日志分割，最多有10个同类文件。既所有的日志文件，最多只会达到200MB，无需担心日志文件过于庞大。

