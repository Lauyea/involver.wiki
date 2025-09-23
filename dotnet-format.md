Create `.editorconfig` file

```
# 檢查是否有格式錯誤（僅顯示，不自動修正）
dotnet format --verify-no-changes --verbosity diagnostic
```
如果發現錯誤，就執行以下命令自動修正所有找到的格式錯誤
```
dotnet format --verbosity diagnostic
```