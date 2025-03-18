# Engine类初始化构建指标和`eval_func`函数

## 初始化`eval_func`[函数](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L93)

![image](https://github.com/user-attachments/assets/15c19143-48de-4ae0-8868-0320f5ac8446)


## `init`中构建eval的[指标](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L159)

![image](https://github.com/user-attachments/assets/ea8d683c-241a-4d18-8a4a-03727d8db40f)

# `engine.eval()`调用
eval()函数中的[self.eval_func](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L492)

![image](https://github.com/user-attachments/assets/9a400561-f56e-4233-9fe5-e3258adb5aff)

# 动态指定self.eval_func
在`evaluation=ppcls/engine/evaluation/__init__.py`中找到`'classification'+'_eval'`

![image](https://github.com/user-attachments/assets/8648362c-a4c4-4d08-9d7f-9276bbe1e898)

`classification_eval`函数来自

![image](https://github.com/user-attachments/assets/68e4d101-2c78-4ae7-834c-4b23ea7aa7b9)

# `classification_eval`函数
## 使用到的变量
![mermaid-2025318 183319](https://github.com/user-attachments/assets/e1a01909-3e52-48db-8957-5c0915847602)
## 流程图
![mermaid-2025318 183624](https://github.com/user-attachments/assets/c8443feb-d5dd-428b-9934-11f0e471fb79)
