# 對CKAN的GET請求
## 確認GET API
```
get localhost:9000/api/ckan/
```
正常頁面響應：ckan get api working well.<br>
正常命令響應：ckan get api working well.<br>
## package_list｜獲得所有資料集列表
```
get localhost:9000/api/ckan/package_list
```
正常頁面響應：資料集之name的json格式<br>
正常命令響應：200 or 304<br>

## package_show｜獲得指定資料集資訊
```
get localhost:9000/api/ckan/package_show
```
正常頁面響應：指定資料集之詳細資訊的json格式<br>
正常命令響應：200 or 304<br>

### 指定參數之定義
#### headers
Authorization(ckan token)
#### params
1. datasetName(資料集的name欄位)<br>

## user_info｜獲得指定使用者資訊
```
get localhost:9000/api/ckan/user_info
```
正常頁面響應：指定使用者之詳細資訊的json格式<br>
正常命令響應：200 or 304<br>

### 指定參數之定義
#### headers
Authorization(ckan token)
#### params
1. id(使用者的username/id欄位)<br>

```
ex.
localhost:9000/api/ckan/package_show?datasetName=x-ray
```
## package_search｜獲得資料集列表（附帶查詢、限制筆數等參數）
```
get localhost:9000/api/ckan/package_search
```
正常頁面響應：在限制數量的範圍下返回資料集之詳細資訊<br>
正常命令響應：200 or 304<br>
> 若查詢參數皆空，就等同`package_list`功能
> 此項API預設都包含顯示`token範圍的private資料集`

### 指定參數之定義
#### headers
Authorization(ckan token)
#### params
1. searchQuery<br>
  > (string/查詢關鍵字用的，目前看下來是package_show內提到的資訊都可以查詢)
2. begin<br>
  > (int/限制從第n筆回傳資料)
3. limit<br>
  > (int/限制回傳的資料有n筆)

```
ex.
get localhost:9000/api/ckan/package_search?limit=8
```

## group_list｜獲得群組列表
```
get localhost:9000/api/ckan/group_list
```
正常頁面響應：群組清單<br>
正常命令響應：200 or 304<br>

### 指定參數之定義
#### params
1. id(組織id/name欄位)<br>
  > 若不填入id則回傳所有群組
```
ex.
get localhost:9000/api/ckan/group_list?id=cdc
```

## tag_list｜獲得標籤列表
```
get localhost:9000/api/ckan/tag_list
```
正常頁面響應：標籤清單<br>
正常命令響應：200 or 304<br>
```
ex.
get localhost:9000/api/ckan/tag_list
```

## organization_list｜獲得組織列表
```
get localhost:9000/api/ckan/organization_list
```
正常頁面響應：群組清單<br>
正常命令響應：200 or 304<br>
```
ex.
get localhost:9000/api/ckan/organization_list
```

## group_package_list｜獲得指定群組資料集列表
```
get localhost:9000/api/ckan/group_package_list
```
正常頁面響應：指定群組的資料集清單<br>
正常命令響應：200 or 304<br>
#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的group_id 或 group_name

```
ex.
get localhost:9000/api/ckan/group_package_list?id=medical-image
```

## tag_package_list｜獲得指定標籤資料集列表
```
get localhost:9000/api/ckan/tag_package_list
```
正常頁面響應：指定標籤的資料集清單<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的tag_id 或 tag_name

```
ex.
get localhost:9000/api/ckan/tag_package_list?id=mri
```

## organization_package_list｜獲得指定組織資料集列表
```
get localhost:9000/api/ckan/organization_package_list
```
正常頁面響應：指定組織的資料集清單<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的org_id 或 org_name

```
ex.
get localhost:9000/api/ckan/organization_package_list?id=national-taipei-university-of-nursing-and-health-scienses
```

## group_info｜獲得指定群組資訊
```
get localhost:9000/api/ckan/group_info
```
正常頁面響應：指定群組資訊列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`group_id`或`group_name`

```
ex.
get localhost:9000/api/ckan/group_info?id=drone
```

## tag_info｜獲得指定標籤資訊
```
get localhost:9000/api/ckan/tag_info
```
正常頁面響應：指定標籤資訊列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`tag_id`或`tag_name`

```
ex.
get localhost:9000/api/ckan/tag_info?id=mri
```

## organization_info｜獲得指定群組資訊
```
get localhost:9000/api/ckan/organization_info
```
正常頁面響應：指定組織資訊列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`org_id`或`org_name`

```
ex.
get localhost:9000/api/ckan/organization_info?id=national-taipei-university-of-nursing-and-health-scienses
```

## collaborator_list｜獲得指定資料集協作者列表
```
get localhost:9000/api/ckan/collaborator_list
```
正常頁面響應：指定資料集協作者列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`package_id`

```
ex.
get localhost:9000/api/ckan/collaborator_list?id=testapi
```

## collaborator_list_for_user｜獲得指定使用者名下有參與的協作資料集列表
```
get localhost:9000/api/ckan/collaborator_list_for_user
```
正常頁面響應：指定使用者名下有參與的協作資料集列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`user_id`/`user_name`

```
ex.
get localhost:9000/api/ckan/collaborator_list_for_user?id=test1
```

## organization_list_for_user｜獲得指定使用者所隸屬的組織列表
```
get localhost:9000/api/ckan/organization_list_for_user
```
正常頁面響應：指定指定使用者所隸屬的組織列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`user_id`/`user_name`

```
ex.
get localhost:9000/api/ckan/organization_list_for_user?id=test1
```

## package_group_list｜獲得指定資料及的群組列表
```
get localhost:9000/api/ckan/package_group_list
```
正常頁面響應：獲得指定資料及的群組列表<br>
正常命令響應：200 or 304<br>

#### headers
Authorization(ckan token)
### 指定參數之定義
#### params
1. id<br>
  > 要查詢的`package_id`/`package_name`

```
ex.
get localhost:9000/api/ckan/package_group_list?id=ihd-ct
```