Origin目录下包括
1、Projects目录
2、CMake目录
3、BUILD目录（工程输出目录，包括dll， lib， exe）
4、INSTALL目录
5、PACKAGES目录
6、其他目录，例如Script、doc等，暂时未添加

**************************************************************************************************************
1、Projects目录：
    包含的是一个个独立的工程目录，可以是需要重新编译的第三方库，如sqlite3、opencv、gdal等；也可以是Origin的库目录，如

OrgCore；以及需要发布的exe程序，如OrgDataComm等。

目录结构：
==project1

====CMakeList.txt

====...

==project2

====CMakeList.txt

====...

==projectN...

   每个工程拥有自己独立的编译规则，参见CMakeList.txt的文件内容。

**************************************************************************************************************

2、CMake目录
   该目录存放的是cmke模块，规定了一下编译原则，以及功能模块，持续改进中。。。

==ORIGIN.cmake（环境设置）

==...
**************************************************************************************************************
3、BUILD目录
   该目录是工程的输出目录，输出项包括（dll, lib, exe），目录结构如下：

==bin

====x86

======debug

========named.dll

========named.exe

======release

========name.dll

========name.exe

====x64

======debug

========named.dll

========named.exe

======release

========name.dll

========name.exe

==lib

====x86

======debug

========named.lib

======release

========name.lib

====x64

======debug

========named.lib

======release

========name.lib

**************************************************************************************************************
4、INSTALL目录
    该目录存放的是发布的库目录，包括第三方库（自己重新编译的，或者是发布包）、以及我们自己生成的库，目录结构如下：
==libname

=====include

=====bin

=====lib
    bin目录和lib目录的结构同BUILD目录,例如sqlite3的INSTALL目录如下（x64,release）：
INSTALL_ROOT
==sqlite3

====include

======sqlite3.h

======sqlite3ext.h

====bin

======x64

========release

==========sqlite3.dll

====lib

======x64

========release

==========sqlite3.lib
**************************************************************************************************************
5、PACKAGES目录
    该目录存放的是发布的安装包文件
**************************************************************************************************************

第二部分：
    熟悉Origin的目录结构之后，接下来就是如何进行开发的问题。

    1、创建目录：代码拷贝到本地之后，例如是拷贝到D:/Origin下，版本库内只有Projects和CMake目录，

需要自己创建BUILD目录、INSTALL目录、PACKAGES目录，为方便起见，全部创建在“D:/Origin”文件夹下；

    2、设置环境变量：添加环境变量 

ORIGIN_BUILD_ROOT = D:/Origin/Build;

ORIGIN_INSTALL_ROOT = D:/Origin/Install; 

ORIGIN_PACKAGES_ROOT = D:/Origin/Packages; 

ORIGIN_ARCHITECTURE = x64(x86);  

ORIGIN_BUILD_TYPE = release(debug); 

      具体路径根据实际情况设定。后期持续改进更新，写成脚本！

    3、新建一个工程，在Project下创建目录，例如sqlite3，将源码拷贝到相关目录下，目录结构根据实际情况而定，

编写相应的CMakeList.txt。

     lib库参见sqlite3的CMakeList.txt；exe 参见 OrgDataComm的CMakeList.txt; 持续改进更新！

    4、利用CMake生成工程（略），如果使用VS2010的话，需要注意.Net兼容问题，如果安装了.Net4.5，

将VS2010下的两个cvtres.exe删除或该名！！！

C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\bin\cvtres.exe

C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\bin\amd64\cvtres.exe

    5、如果需要生成发布包，下载NSIS工具安装！

