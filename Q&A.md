（需要增加的新功能或需要写进guide的内容）

Q：当UInt的位宽定义过大时，会卡住  
A：添加stdcell的功能 

Q：when().then().otherwise()多级嵌套可读性下降  
A：可用\分行，重新排版，或进行中间变量赋值 

Q：循环声明电路元素  
A：self.set函数(原setattr) 

Q：支持2进制赋值  
A：UInt("n'bxxxxx") 

Q：由于使用函数，长逻辑表达式的可读性和编写能力下降  
A：暂可对中间过程，进行中间量赋值 

Q：{n{signal}}，使用现在的方案，转成verilog后太过冗长  
A： 

Q：模块间信号连接时还要指定方向，但是模块本身接口方向定义过一次，有些重复，以及inout如何连接  
A： 

Q：给生成的verilog插入注释  
A： 

Q：缺少位移操作  
A：已增加，需写入guide

Q：generate_verilog()给子模块自动生成v文件  
A：generate_verilog(true) 

Q：生成verilog的顺序是按照声明的顺序生成的，和正常的编程习惯不太相符  
A： 