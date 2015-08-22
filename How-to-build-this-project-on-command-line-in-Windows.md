
# 如何在Windows系統上使用命令列來編譯/調適/除錯JComicDownloader

1. 下載 JDK(http://www.oracle.com/technetwork/java/javase/downloads/index.html)
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_01.PNG)

如果系統是64位元，可選擇x64，若不清楚則選擇i586就可以了
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_02.PNG)

2. 安裝 JDK，要把安裝路徑記起來，等一下設定JAVA_HOME會用到
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_03.PNG)

3. 設定JAVA_HOME至環境變數，可參考此篇步驟教學(https://java.com/zh_TW/download/help/path.xml):
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_05.PNG)

3. 下載Maven(https://maven.apache.org/download.cgi)
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_06.PNG)

4. 將Maven解壓縮到特定位置 (ex. _C:\MY\DEV\apache-maven-3.3.3_)
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_07.PNG)

5. 到下載JComicDownloader專案
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_08.PNG)

6. 解壓縮JComicDownloader專案到特定位置 (ex. _C:\MY\DEV\JComicDownloader-master_)
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_09.PNG)

7. 開啟命令提示字元視窗，進入到JcomicDownloader專案路徑，鍵入 `"剛剛的Maven路徑\bin\mvn" package` (ex. `"C:\MY\DEV\apache-maven-3.3.3\bin\mvn" package`)，便會開始編譯連結並下載相依函式庫。
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_10.PNG)

8. 編譯完成會顯示成功並產生jar檔，預設位於target資料夾內。
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_11.PNG)

8. 欲執行jar檔並調適除錯，可鍵入 `java -cp target/JComicDownloader-v5.21-SNAPSHOT.jar jcomicdownloader.ComicDownGUI`
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_12.PNG)

9. 很快JComicDownloader執行起來，接下來就能進行測試了。
![](https://github.com/abc9070410/JComicDownloader/raw/gh-pages/screenshot/How_to_build_this_project_on_command_line_in_Windows/20150821_JCD_Maven_13.PNG)
