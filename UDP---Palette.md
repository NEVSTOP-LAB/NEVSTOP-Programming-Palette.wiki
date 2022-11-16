![image](https://user-images.githubusercontent.com/8196752/202173627-1c343631-7123-4685-b9a9-a6ebe7506d7f.png)

## UDP数据收发（Memory)

数据通过UDP收发，超过UDP限制大小后，会自动分包发送

- UDP Read Memory
- UDP Write Memory

## UDP Data Array数据收发 (Array/VIM)

数据数组通过UDP收发，超过UDP限制大小后，会自动分包发送。

- UDP Read Data Array
- UDP Read Data Array By Siglepack： 收到单个数据包也认为数据已收到
- UDP Write Data Array ： 必须连续收到所有数据包则认为数据已收到

