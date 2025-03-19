# Engine类初始化构建指标和`eval_func`函数

## 初始化`eval_func`[函数](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L93)

![image](https://github.com/user-attachments/assets/15c19143-48de-4ae0-8868-0320f5ac8446)

**动态指定**`self.eval_func`<br>
在`evaluation=ppcls/engine/evaluation/__init__.py`中找到`'classification'+'_eval'`<br>
![image](https://github.com/user-attachments/assets/8648362c-a4c4-4d08-9d7f-9276bbe1e898)<br>
可以得知在**本例**中, **`self.eval` = `classification_eval`**

## `init`中构建eval的[指标](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L159)

![image](https://github.com/user-attachments/assets/ea8d683c-241a-4d18-8a4a-03727d8db40f)<br>
发现核心函数[`build_metrics`](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/metric/__init__.py#L70)<br>
![image](https://github.com/user-attachments/assets/51a0e935-5c20-4e56-aea7-75764441c837)<br>
可以发现`self.eval_metrics_func`是一个名为[`CombinedMetrics`](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/metric/__init__.py#L29)的类<br>
![image](https://github.com/user-attachments/assets/68ff5995-f722-4e3d-b0ac-4b85b8168b85)<br>
在**本例**中,**`self.eval_metrics_func` = `CombinedMetrics(config_list=[ATTRMetric])`**
> 在代码中，`eval`是 Python 的一个内置函数，用于将字符串作为表达式求值并返回结果。它的作用是动态地执行字符串形式的 Python 表达式。<br>

`self.eval_metrics_func`中需要**重点关注**的两个方法<br>
`forward()`: 计算指标并更新一个指标的字典, 对应`ATTRMetric`的`forward()`方法<br>
`attr_res()`: 根据指标的存储结果计算最终所需的指标, 对应`ATTRMetric`的`attrmeter`属性([`AttrMeter`](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/utils/misc.py#L74)类)的`res()`方法<br>
![截图 2025-03-19 10-40-10](https://github.com/user-attachments/assets/19d3baa8-0d6d-4e61-89a6-dc7acae0ee8d)


# `engine.eval()`调用
eval()函数中的[self.eval_func](https://github.com/yyq19990828/PaddleClas/blob/19e9cfeaf4b97579b350efc9ec60494c5ed88e9a/ppcls/engine/engine.py#L492)

![image](https://github.com/user-attachments/assets/9a400561-f56e-4233-9fe5-e3258adb5aff)


`classification_eval`函数来自

![image](https://github.com/user-attachments/assets/68e4d101-2c78-4ae7-834c-4b23ea7aa7b9)

# `classification_eval`函数
## 使用到的变量
![mermaid-2025318 183319](https://github.com/user-attachments/assets/e1a01909-3e52-48db-8957-5c0915847602)
## 流程图
![mermaid-2025318 183624](https://github.com/user-attachments/assets/c8443feb-d5dd-428b-9934-11f0e471fb79)
