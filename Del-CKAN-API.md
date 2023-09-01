## 對指定附件進行刪除
```
delete localhost:9000/api/ckan/resource_delete
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：
> {`success`: 成功的檔名陣列,`fail`: 失敗的檔名陣列}

<br>

### application/json指定參數之定義(非全數，\*為必填)
1. **\*resource_id(指定附件之id欄位，陣列型態)**<br>
> ex. {"resource_id": ["id1","id2"]}
> 僅需傳private的附件id即可