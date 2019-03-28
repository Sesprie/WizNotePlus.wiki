## 1 下载 WizNotePlus

从项目下载预编译的 WizNotePlus AppImage 包：https://github.com/altairwei/WizNotePlus/releases

## 2 方案一：AppImageLauncher

### 下载并安装 AppImageLauncher

直接去该项目的 [Release](https://github.com/TheAssassin/AppImageLauncher/releases) 页面下载并安装对应版本软件包。

#### 整合 AppImage 的方法

只需要运行 AppImage 包，AppImageLauncher 就会检查它是否已经整合入桌面了。如果没有，AppImageLauncher 就会弹出一个对话框询问你是要要整合 AppImage 。

## 3 方案二：appimaged

### 下载并安装 appimaged

可以使用 appimaged 提供的系统服务来将 AppImage 整合入桌面环境。

下载预编译好的 appimaged ，并添加执行权限：

```shell
wget "https://github.com/AppImage/appimaged/releases/download/continuous/appimaged-x86_64.AppImage"
chmod a+x appimaged-x86_64.AppImage
```

以管理员权限执行安装命令:

```shell
sudo ./appimaged-x86_64.AppImage --install
```

另外一种安装方式是 deb 包:

```shell
# Download the .deb file from https://github.com/AppImage/appimaged/releases
sudo dpkg -i appimaged_*.deb
systemctl --user add-wants default.target appimaged
systemctl --user start appimaged
```

安装完成后需要注销账户重新登入。

### 将 AppImage 放入指定位置

appimaged 将会把下列位置的 AppImage 注册入桌面环境，这里我们建议把 WizNote-x86_64.AppImage 放入 `~/.local/bin`：

- `$HOME/Downloads` (or its localized equivalent, as determined by `G_USER_DIRECTORY_DOWNLOAD` in glib)
- `$HOME/.local/bin`
- `$HOME/bin`
- `$HOME/Applications`
- `/Applications`
- `/isodevice/Applications`
- `/isofrom/Applications`
- `/run/initramfs/isoscan/Applications`
- `/run/archiso/img_dev/Applications`
- `/lib/live/mount/findiso/Applications`
- `/opt`
- `/usr/local/bin`

