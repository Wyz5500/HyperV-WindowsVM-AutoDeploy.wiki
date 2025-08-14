ImageIndex，即 Windows 映像索引，用来索引 Windows 版本，不同映像中 Windows 版本和索引可能不同。 <br>
获取 ImageIndex 步骤：
1. 双击挂载并打开 iso 镜像，进入 sources 目录内
3. 找到 install.wim/install.esd，右键复制文件地址
5. 以管理员身份打开 PowerShell，运行命令：Get-WindowsImage -ImagePath <刚刚复制的文件地址>，运行成功会输出类似以下结果：
```
PS C:\Users\Wyz5500> Get-WindowsImage -ImagePath "F:\sources\install.wim"

ImageIndex       : 1
ImageName        : Windows 11 家庭版
ImageDescription : Windows 11 家庭版
ImageSize        : 19,173,919,568 bytes

ImageIndex       : 2
ImageName        : Windows 11 家庭单语言版
ImageDescription : Windows 11 家庭单语言版
ImageSize        : 19,171,506,333 bytes

ImageIndex       : 3
ImageName        : Windows 11 教育版
ImageDescription : Windows 11 教育版
ImageSize        : 19,684,176,079 bytes

ImageIndex       : 4
ImageName        : Windows 11 专业版
ImageDescription : Windows 11 专业版
ImageSize        : 19,686,886,888 bytes

ImageIndex       : 5
ImageName        : Windows 11 专业教育版
ImageDescription : Windows 11 专业教育版
ImageSize        : 19,684,226,717 bytes

ImageIndex       : 6
ImageName        : Windows 11 专业工作站版
ImageDescription : Windows 11 专业工作站版
ImageSize        : 19,684,277,355 bytes

PS C:\Users\Wyz5500>
```
然后把要安装的 Windows 版本对应的索引填写到脚本中 $imageIndex 处即可