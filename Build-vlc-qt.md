1. Скачать https://github.com/vlc-qt/vlc-qt
![Qt](https://github.com/nechosa/cctv/blob/master/windows/01.png)
2. Открыть Qt5.3.0 for Desktop (MinGW 4.8 32 bit) от имени Администратора
![Qt](https://github.com/nechosa/cctv/blob/master/windows/02.png)
3. Найти cmake-gui
![Qt](https://github.com/nechosa/cctv/blob/master/windows/03.png)
4. Открыть cmake-gui в консоли
![Qt](https://github.com/nechosa/cctv/blob/master/windows/04.png)
5. cmake версия 3.1.1
<p>
![Qt](https://github.com/nechosa/cctv/blob/master/windows/05.png)
</p>
6. Указать исходники vlc-qt + создать папку  build
![Qt](https://github.com/nechosa/cctv/blob/master/windows/06.png)
7. Выбрать Mingw Makefiles
![Qt](https://github.com/nechosa/cctv/blob/master/windows/07.png)
8. Нажать кнопку Configure 
![Qt](https://github.com/nechosa/cctv/blob/master/windows/08.png)
1.9 Таблица конфигурации

<table><td><tr>Name</tr><tr>Value</tr><tr>Пояснение</tr></td></table>
BUILD_TESTS	true	флаг компиляции тестов
СMAKE_BUILD_TYPE	Release	Debug, Release, Debug and Release
CMAKE_GNUUtoMS		хз
CMAKE_INSTALL_PREFIX	C:/Program Files (x86)/vlc-qt	папка куда поставятся бинарник, либы и хедеры
GCC_EH_METHOD	dw2	хз
GIT	PATH	Путь к Git
LIBVLCCORE_LIBRARY	C:/Program Files (x86)/vlc-qt/bin/libvlccore.dll	Путь к ядру библиотеки vlc 
LIBVLC_INCLUDE_DIR	c:/Program Files (x86)/VideoLAN/VLC/sdk/include	Путь к хедерам vlc
LIBVLC_ LIBRARY	C:/Program Files (x86)/vlc-qt/bin/libvlc.dll	Путь к библиотекам vlc
Qt5Core_Dir	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Core	
Qt5Gui_Dir	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Gui	
Qt5Network	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Network	
Qt5Qml	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Qml	
Qt5Quick	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Quick	
Qt5Widgets	C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Widgets	
Static	false	
WITH_ANGLE	false	
WITH_GLES	false	

