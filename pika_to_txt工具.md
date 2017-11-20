## 名称：
pika_to_txt

## 位置：
pika/tools/pika_to_txt

## 目的：
#### 离线迁移pika的kv数据到txt文本

## txt格式:
#### [key_length][key][value_length][value]
注意: 长度使用`uint32_t `

## 使用：
```
Usage: ./pika_to_txt db_path [filename]
example: ./pika_to_txt ~/db data.txt

```

## 地址：
- 代码：https://github.com/Qihoo360/pika/tree/master/tools/pika_to_txt
