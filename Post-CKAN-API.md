# 對CKAN的POST請求
## 確認POST API
```
post localhost:9000/api/ckan/
```
正常頁面響應：ckan post api working well.<br>
正常命令響應：ckan post api working well.<br>

## package_create｜創建資料集
```
post localhost:9000/api/ckan/package_create
```
正常頁面響應：{`package_id`: 資料集id}<br>
### (必要)Header參數
```
Authorization
```

### body指定參數之定義(非全數，\*為必填)
1. **\*name(資料集的name欄位)**<br>
2. **\*title(資料集的標題欄位)**<br>
3. author(資料集的作者欄位)<br>
4. author_email(資料集的作者電郵欄位)<br>
5. **\*maintainer(資料集的維護者欄位)**<br>
6. **\*maintainer_email(資料集的維護者電郵欄位)**<br>
7. notes(資料集的描述說明欄位)<br>
8. **\*owner_org(資料集的擁有組織)**<br>
9. **\*group(資料集的擁有群組)**<br>

## package_patch｜編輯資料集
```
post localhost:9000/api/ckan/package_patch
```
正常頁面響應：{`status`: {`private`: `200`},{`public`: `200`}}<br>
### (必要)Header參數
```
Authorization
```

### body指定參數之定義(非全數，\*為必填)
1. **\*id(資料集的name/id欄位)**<br>
2. title(資料集的標題欄位)<br>
3. author(資料集的作者欄位)<br>
4. author_email(資料集的作者電郵欄位)<br>
5. maintainer(資料集的維護者欄位)<br>
6. maintainer_email(資料集的維護者電郵欄位)<br>
7. notes(資料集的描述說明欄位)<br>
8. owner_org(資料集的擁有組織)<br>
9. groups(資料集的擁有組織)<br>

## resource_create｜對指定資料集添加附件
```
post localhost:9000/api/ckan/resource_create
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：
> 200

<br>

> 要以`multipart/form-data`方式傳送，而不是`application/json`
### form-data指定參數之定義
1. **\*package_id(指定資料集之name欄位，需為私有資料集格式)**<br>
2. **\*resourceFile(檔案的欄位名稱，單次呼叫僅接受單個檔案)**
  > 附件命名規則：任意<br>
3. **\*resourceName(檔案名稱)**
  > 請以file.name欄位代入填寫，中文檔名編譯問題，破問題。

## index_create｜對指定資料集添加索引
```
post localhost:9000/api/ckan/index_create
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：
> {`id`:索引檔id,`indexName`:索引檔標題}

<br>

### application/json指定參數之定義
1. **\*package_id(指定資料集之name欄位，需為私有資料集格式)**<br>
2. symptoms(病徵名稱陣列)<br>
> 非包含_[type]_的特殊命名方式

## resource_patch｜對指定附件更新資訊
```
post localhost:9000/api/ckan/resource_patch
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：
> 請求成功`200`
> 請求失敗`500`

<br>

> 要以`multipart/form-data`方式傳送，而不是`application/json`
### form-data指定參數之定義(非全數，\*為必填)
1. **\*id(指定附件之id欄位)**<br>
2. resourceFile(檔案的欄位名稱)<br>
3. description(附件的說明欄位)<br>
4. name(附件的顯示名稱)<br>
>  附件命名規則：任意<br>

## package_filter｜獲得篩選條件資料集列表
```
post localhost:9000/api/ckan/package_filter
```
正常頁面響應：{success:200,conditions:[條件列表],data:[資料集列表]}<br>
正常命令響應：200 or 304<br>

### (必要)Header參數
```
Authorization
```
### application/json指定參數之定義
1. package_search:{searchQuery,begin,limit}<br>
2. group_package_list:{`id`}<br>
3. tag_package_list:{`id`}<br>
4. organization_package_list:{`id`}<br>
> 若不存在上述任何一個條件，則會被回傳`403`

## collaborator_edit｜對指定資料集更新指定使用者之權限
```
post localhost:9000/api/ckan/collaborator_edit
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
2. **\*userID(指定使用者之id/name欄位)**<br>
3. **\*role(指定權限等級)**<br>
  > `admin`/`editor`/`member`

## organization_member_edit｜對指定組織更新指定使用者之權限
```
post localhost:9000/api/ckan/organization_member_edit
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
2. **\*user(指定使用者之id/name欄位)**<br>
3. **\*role(指定權限等級)**<br>
  > `admin`/`editor`/`member`

## group_member_edit｜對指定群組更新指定使用者之權限
```
post localhost:9000/api/ckan/group_member_edit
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
1. **\*id(指定群組之id/name欄位)**<br>
2. **\*user(指定使用者之id/name欄位)**<br>
3. **\*role(指定權限等級)**<br>
  > `admin`/`editor`/`member`

## organization_group_append｜給指定組織新增群組
```
post localhost:9000/api/ckan/organization_group_append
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
1. **\*name(指定群組之name欄位)**<br>
2. **\*owner_org(指定組織之name欄位)**<br>
3. **\*title(指定群組之顯示標題)**<br>
  > 若新增的是`既有群組`，則此項不填