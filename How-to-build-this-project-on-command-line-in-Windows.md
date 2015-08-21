
# 如何在Windows系統上使用命令列來編譯/調適/除錯JComicDownloader

1. 下載 JDK(http://www.oracle.com/technetwork/java/javase/downloads/index.html)


2. 安裝 JDK


2. 設定JAVA_HOME至環境變數，可參考此篇步驟教學(https://java.com/zh_TW/download/help/path.xml):



3. 下載Maven(https://maven.apache.org/download.cgi)

4. 將Maven解壓縮到特定位置 (ex. C:\MY\DEV\apache-maven-3.3.3)


5. 下載JComicDownloader專案


6. 解壓縮JComicDownloader專案到特定位置 (ex. C:\MY\DEV\JComicDownloader-master)


7. 開啟命令提示字元視窗，進入到JcomicDownloader專案路徑，鍵入 "剛剛的Maven路徑\bin\mvn" package (ex. "C:\MY\DEV\apache-maven-3.3.3\bin\mvn" package)，便會開始編譯連結並下載相依函式庫。


8. 編譯完成會顯示成功並產生jar檔。


8. 欲執行jar檔並調適除錯，可鍵入 java -cp target/JComicDownloader-v5.21-SNAPSHOT.jar jcomicdownloader.ComicDownGUI

9. 很快JComicDownloader執行起來，接下來就能進行測試了。
