## 【註解】group_organization_patch｜將指定群組改為其他組織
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