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

<table>
<tr><td>Name</td><td>Value</td><td>Пояснение</td></tr>
<tr><td>BUILD_TESTS</td><td>true	</td><td>флаг компиляции тестов</td></tr>
<tr><td>СMAKE_BUILD_TYPE</td><td>Debug, Release, Debug and Release</td><td></td></tr>
<tr><td>CMAKE_GNUUtoMS</td><td>...</td><td>...</td></tr>
<tr><td>CMAKE_INSTALL_PREFIX</td><td>C:/Program Files (x86)/vlc-qt</td><td>папка куда поставятся бинарник, либы и хедеры</td></tr>
<tr><td>GCC_EH_METHOD</td><td>dw2</td><td>...</td></tr>
<tr><td>GIT	</td><td>...</td><td>Путь к Git</td></tr>
<tr><td>LIBVLCCORE_LIBRARY</td><td>C:/Program Files (x86)/vlc-qt/bin/libvlccore.dll</td><td>Путь к ядру библиотеки vlc</td></tr>
<tr><td>LIBVLC_INCLUDE_DIR</td><td>C:/Program Files (x86)/VideoLAN/VLC/sdk/include</td><td>Путь к хедерам vlc</td></tr>
<tr><td>LIBVLC_ LIBRARY</td><td>C:/Program Files (x86)/vlc-qt/bin/libvlc.dll</td><td>Путь к библиотекам vlc</td></tr>
<tr><td>Qt5Core_Dir</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Core</td><td>...</td></tr>
<tr><td>Qt5Gui_Dir</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Gui</td><td>...</td></tr>
<tr><td>Qt5Network</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Network</td><td>...</td></tr>
<tr><td>Qt5Qml</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Qml</td><td>...</td></tr>
<tr><td>Qt5Quick</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Quick</td><td>...</td></tr>
<tr><td>Qt5Widgets</td><td>C:/Qt/Qt5.3.0/5.3/mingw482_32/lib/cmake/Qt5Widgets</td><td>...</td></tr>
<tr><td>Static	</td><td>false</td><td>...</td></tr>
<tr><td>WITH_ANGLE</td><td>false</td><td>...</td></tr>
<tr><td>WITH_GLES</td><td>false</td><td>...</td></tr>
</table>
