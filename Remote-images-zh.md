[手册首页](https://github.com/fenghansen/WebCompare/wiki) · [English](https://github.com/fenghansen/WebCompare/wiki/Remote-images)

## 桌面版直接看服务器上的图

在自己电脑上打开 Personal，进入「选图 → SSH 管理」，添加服务器地址或已有 SSH 配置中的 Host 别名。可以使用本机 SSH agent、密钥或密码。首次连接时，和服务器管理员核对主机指纹，再点信任。

在「来源」选择这台服务器，填远端实验目录的绝对路径，例如 `/data/experiments/run-03`。缩略图会出现在文件区，勾选后的并排、缩放、差分和本地图片操作一样。远端不需要安装 WebCompare。

## 在服务器运行 WebCompare，本地浏览器看图

如果能登录服务器，也可以把比较服务直接开在结果旁边。在服务器自己的目录执行：

```sh
git clone https://github.com/fenghansen/WebCompare.git
cd WebCompare
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -c requirements.lock .
webcompare serve --host 127.0.0.1 --port 7865
```

保持服务运行。在自己的电脑另开一个终端：

```sh
ssh -N -L 7865:127.0.0.1:7865 user@server
```

浏览器打开 `http://127.0.0.1:7865`。这时「本机目录」是服务器的磁盘，直接填实验目录即可。

Personal 默认免密码。显式监听 `0.0.0.0` 时，能连到端口的人都能读取服务账号有权访问的文件。多人共用时可选带本地账号与访客权限的 Server 模式。
