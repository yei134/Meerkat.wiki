## group_organization_patch｜將指定群組改為其他組織
```
patch localhost:9000/api/ckan/group_organization_patch
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：
> 請求成功`200`
> 請求失敗`500`

<br>

### application/json指定參數之定義(\*為必填)
1. **\*id1(被更換的組織id/name欄位)**<br>
2. **\*id2(要更換的組織id/name欄位)**<br>
3. **\*group(要進行更換的群組id/name欄位)**<br>