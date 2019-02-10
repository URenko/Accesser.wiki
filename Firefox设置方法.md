1. 启动程序，待`server started at 127.0.0.1:7655`出现则启动正常。

2. 打开Firefox的选项。

![打开FIrefox的选项](https://i.loli.net/2019/02/10/5c5fb871f344a.png)

3. 选择`常规`，翻到最后，点开`网络设置`→`设置`。

![网络设置](https://i.loli.net/2019/02/10/5c5fb92c54670.png)

4. 选择`自动代理配置的URL（PAC）`，填入`http://127.0.0.1:7654/pac/`，并选择`确定`退出。

![编辑PAC](https://i.loli.net/2019/02/10/5c5fb9486de31.png)

5. 选择`隐私与安全`，翻到最后，点开`证书`→`查看证书`。

![证书设置](https://i.loli.net/2019/02/10/5c5fb961cfb2a.png)

6. 选择`导入`。

![证书管理器](https://i.loli.net/2019/02/10/5c5fb9795169c.png)

7. 到Accesser的`CERT`文件夹下，选择`root.crt`打开。如果您使用的一键程序，可以在[网页](http://localhost:7654/)中选择**打开程序目录**以确定证书位置。

![选择证书](https://i.loli.net/2019/02/10/5c5fb98d0d3bb.png)

8. 这时候会弹出一个对话框问`您要信任"Accesser"用于如下目的吗？`，选择`信任由此证书颁发机构来标识网站`，最后按`确定`退出。

![选择证书](https://i.loli.net/2019/02/10/5c5fb9a326627.png)

9. 现在就可以愉快地使用了(＾o＾)ﾉ

![](https://i.loli.net/2019/02/10/5c5fb9c081a28.png)