
# 电路定义相关关键字

## 常量

- UInt
- SInt

## 端口定义

- Input
- Output

## 内部节点定义

- Wire
- Reg 

## 组合逻辑定义

| 左对齐 | UHDL函数 |UHDL操作符| Verilog操作符 |
| :-----| ----: | -| :----: |
| 单目运算符 | Not | | ! |
||Inverse|~|~|
||SelfAnd||&|
||SelfOr||\||
||SelfXor||^|
||SelfXnor||^~|
|双目运算符|Add|+|+|
||Sub|-|-|
||Mul|*|*|
||And||&|
||Or||\||
||Greater|>|>|
||Less|<|<|
||Equal|==|==|
||NotEqual|!=|!=|
||GreaterEqual|>=|>=|
||LessEqual|<=|<=|
||BitOr|\||\||
||BitAnd|&|&|
||BitXor|^|^|
||BitXnor||^~|
|多目运算符|When(EmptyWhen)||if|
||Case||case|
||Combine||{a,b}|
|双目操作符的向量扩展|AndList||-|
||OrList||-|
||BitAndList||-|
||BitOrList||-|
||BitXorList||-|
||BitXnorList||-|
||BitXnorList||-|
