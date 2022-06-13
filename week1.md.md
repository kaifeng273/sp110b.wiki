## GNU
GNU編譯器套裝（英語：GNU Compiler Collection，縮寫為GCC），一套程式語言編譯器，以GPL及LGPL授權條款所發行的自由軟體。GCC常被認為是跨平台編譯器的事實標準。1985年由理察·馬修·斯托曼開始發展，現在由自由軟體基金會負責維護工作。
原名為GNU C語言編譯器（GNU C Compiler），因為它原本只能處理C語言。GCC在釋出後很快地得到擴展，變得可處理C++。之後也變得可處理Fortran、Pascal、Objective-C、Java、Ada，Go與其他語言。

經過編譯,組譯,連結 產生執行檔
```
gcc hello.c -o hello  
```
先編譯再組譯 形成執行檔
```
gcc main.c sum.s -o run
```
連結檔案 輸出執行檔
```
gcc main.o sum.o -o run
```