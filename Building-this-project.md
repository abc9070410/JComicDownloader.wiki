本文章將會說明如何建置 JComicDownloader 專案。

# NetBeans
1. 在啟動 NetBeans 以後，建立新 Project<br/>
![](images\building-this-project\netbeans-new-proj.png)
2. 選擇 Java Project<br/>
![](images\building-this-project\netbeans-java-proj.png)
3. 把 Project 的名稱設定為 `JComicDownloader`<br/>
![](images\building-this-project\netbeans-java-proj.png)
4. 使用 Git 或例如 TortoiseGit 等工具把原始碼 clone 到 project folder **的子資料夾**，然後把子資料夾以 `Overwrite All` 方式貼到原 project folder 同一目錄下<br/>
![](images\building-this-project\netbeans-git-clone.png)
5. 在 Project Panel 中的 `External Library` 按右鍵，選擇 `Add JAR/Folder` <br/>
![](images\building-this-project\netbeans-add-jar.png)
6. 選擇 project folder 下的 `./lib` 資料夾， `Reference as` 則選擇 `Absolute Path` <br/>
![](images\building-this-project\netbeans-add-jar.png)
7. 完成圖：<br/>
![](images\building-this-project\netbeans-result.png)

# IntelliJ IDEA
1. 先用 Git 或使用 Git 或例如 TortoiseGit 等工具把原始碼 clone 到 project folder
2. 在 IntelliJ 中建立新 Java Project，並設定 Project 名稱為 `JComicDownloader` ，目錄為先前 Git clone 到的 project folder<br/>
![](images\building-this-project\intellij-new-proj.png)<br/>
![](images\building-this-project\intellij-new-proj-no-tmpl.png)<br/>
![](images\building-this-project\intellij-new-proj-name-path.png)
3. 然後開啟「Project Structure」<br/>
![](images\building-this-project\intellij-proj-str.png)
4. 到 `Artifacts` 一頁<br/>
![](images\building-this-project\intellij-artifacts.png)
5. 按 `Add` ，選擇 `JAR` > `Empty`<br/>
![](images\building-this-project\intellij-jar-empty.png)
6. 按 `Use Existing Manifest...` 按紐<br/>
![](images\building-this-project\intellij-existing-manifest.png)
7. 選定 project folder 中的 `Manifest.mf` 檔案<br/>
![](images\building-this-project\intellij-specify-manifest.png)
8. 儲存設定後，現在就可以按 `Build` > `Make module` 來建立可執行的 `JAR` 檔案
![](images\building-this-project\intellij-make-module.png)