1. fork python git
- https://github.com/huangyhg/cpython.git
2. update to 3.8 branch
3. run cpython\PCbuild\build.dat
4. open cpython\PCbuild\python.vcxproj in VS 2019
5. build python project with x64&debug
6. copy python38_d.lib to C:/ProgramData/Anaconda3GPU/libs
7. Use CMake to generate openCV solution
shown in https://img-blog.csdnimg.cn/20201225105846689.png

8. build openCV with x64&debug

Build started...
1>------ Build started: Project: gen_opencv_python_source, Configuration: Debug x64 ------

2>------ Build started: Project: opencv_python3, Configuration: Debug x64 ------

2>   Creating library D:/opencv/debugX64/lib/Debug/opencv_python3.lib and object D:/opencv/debugX64/lib/Debug/opencv_python3.exp

2>opencv_python3.vcxproj -> D:\opencv\debugX64\lib\python3\Debug\cv2.cp38-win_amd64.pyd

========== Build: 2 succeeded, 0 failed, 40 up-to-date, 0 skipped ==========
 

