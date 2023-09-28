## resource_delete｜對指定附件進行刪除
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

## collaborator_delete｜對指定資料集刪除指定使用者之權限
```
delete localhost:9000/api/ckan/collaborator_delete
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
1. **\*id(指定資料集之id/name欄位)**<br>
2. **\*users(陣列，指定使用者之id/name欄位列表)**<br>

## organization_member_delete｜對指定組織刪除指定使用者之權限
```
delete localhost:9000/api/ckan/organization_member_delete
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
1. **\*id(指定組織之id/name欄位)**<br>
2. **\*users(陣列，指定使用者之id/name欄位列表)**<br>

## 【註解】group_member_delete｜群組剔除指定使用者
```
delete localhost:9000/api/ckan/group_member_delete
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
1. **\*id(群組id/name欄位)**<br>
2. **\*users(陣列，指定使用者之id/name欄位列表)**<br>

## package_purge｜抹除資料集
```
delete localhost:9000/api/ckan/package_purge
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
1. **\*id(指定私有資料集之name欄位)**<br>
  > 傳送api請以`私有資料集``name`為主
2. **\*use_in_private(是否留私有資料集)**
  > `true` & `false`請回傳string

  > `true`:只抹除公有
  
  > `false`:兩邊抹除

## 【註解】organization_group_delete｜刪除指定組織裡的群組列表
```
delete localhost:9000/api/ckan/organization_group_delete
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
1. **\*id(組織id/name欄位)**<br>
2. **\*groups(陣列，指定群組之id/name欄位列表)**<br>