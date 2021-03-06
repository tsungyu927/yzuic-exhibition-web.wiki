### 用 SSH 金鑰下載 Repository 
##### 一般只有第一次會使 clone 載下整個 Repository, 後來一般都使用 pull 較節約效能
```
$ git clone <SSH 網址>
```

### 建立branch
```
$ git branch <branch名字>
```

### 切換 branch
```
$ git checkout <branch名字>
```
## 

# 更新遠端的內容
### 1. 將最新的更改內容下載至本機端(自己的電腦) 
```
$ git pull
```
or
```
$ git pull origin <branch名稱>
```

### 2. 把在本機端(自己的電腦) 所修改的檔案加入版本控制
```
$ git add <檔案名稱>

只加入一個檔案
```
or
```
$ git add .

加入所有檔案
```

### 3. 在本機端(自己的電腦) 做版本控制的紀錄
##### 一定要先 git add 之後才可以打 git commit 指令
```
$ git commit -m "<要備註的訊息>"
```

### 4. 上傳至遠端 (Github)

上傳的同時在遠端創建分支
```
$ git push -u origin <branch名稱>
```

******************************************************************
已經有該分支存在的話執行下列指令
```
$ git push
```
or
```
$ git push origin <branch名稱>

上傳 branch
```

## 
# 合併分支
### 1. 切換 branch
```
$ git checkout <合併目的地的分支>
```

### 2. 執行 git merge
```
$ git merge <要合併的 branch 名稱>
```

### 建議以 master 合併兩個 branch ，不建議 branch 合併 branch    (EX : cat branch & dog branch)
##### 因為cat 跟 dog 這兩個分支都是來自 master 分支，可以想像成是「cat 分支跟 dog 分支啊，你們身上都流著我 master 的血…」的意思，所以如果是 master 不管是要合併 cat 或是 dog 分支，Git 會直接使用快轉模式（Fast Forward）進行合併，說得白一點就是 master 直接「收割」 cat 或 dog 的成果了。
但如果是 cat 跟 dog 這兩個分支要互相合併就不一樣了，雖然它們有同樣的來源，但各自長大之後要合併就不會這麼順利了（想想看要你把你的家產跟你哥哥或姐姐的家產合併在一起…）。在這個情況下，Git 會產生一個額外的 Commit 來處理這件事。一般的 Commit 只會指向某一個 Commit，但這個 Commit 會指向二個 Commit，明確的標記是來自哪兩個分支，親兄弟也是要明算帳啊！
#### → 以 master 當作中間人，兩個 branch 分支分別 merge 到 master上，push 後再建立新的 branch (新功能)，舊的 branch (舊功能) 就可以刪掉了。

##
### 參考資料
[ 新手專用的git常用指令](https://ithelp.ithome.com.tw/articles/10156301)

