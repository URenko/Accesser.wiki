_此内容可能已经过时，如果遇到问题，可从 http://localhost:7654/CERT/root.crt 下载根证书并搜索Firefox的导入方法。_

***


1. 启动程序，待`server started at 127.0.0.1:7655`出现则启动正常。

2. 打开Firefox的选项。

![打开FIrefox的选项](https://i.loli.net/2019/02/10/5c5fb871f344a.png)

3. 选择`常规`，翻到最后，点开`网络设置`→`设置`。

![网络设置](https://i.loli.net/2019/02/10/5c5fb92c54670.png)

4. 选择`自动代理配置的URL（PAC）`，填入`http://127.0.0.1:7654/pac/`，并选择`确定`退出。

![编辑PAC](https://i.loli.net/2019/02/10/5c5fb9486de31.png)

5. 回到[Accesser控制台](http://localhost:7654)，点击**导入证书**。

8. 这时候会弹出一个对话框问`您要信任"Accesser"用于如下目的吗？`，选择`信任由此证书颁发机构来标识网站`，最后按`确定`退出。

![选择证书](https://i.loli.net/2019/02/10/5c5fb9a326627.png)

9. 现在就可以愉快地使用了(＾o＾)ﾉ

![](https://i.loli.net/2019/02/10/5c5fb9c081a28.png)