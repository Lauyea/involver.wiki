## 批量刪除git branches

列出本地所有 branch（加上最後 commit 與對應的遠端）：
```
git branch -vv
```

列出所有遠端 branch：
```
git branch -r
```

批量刪除遠端已經刪掉的 branch（同步清理本地的 remote refs）：
```
git fetch --prune
```

批量清掉這些「遠端已刪，但本地還存在」的 branch
```
git fetch --prune
git branch -vv | grep ': gone]' | awk '{print $1}' | xargs git branch -D
```

-D 是強制刪除，即使沒 merge 也會刪掉，所以要先確定這些 branch 都是舊的、不會再用的。

可以改-d看看。

如果擔心誤刪，可以先只執行到 awk