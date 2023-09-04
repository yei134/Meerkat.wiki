## studies｜對病徵索引做GET請求
```
get localhost:9000/api/raccoon/studies
```
正常頁面響應：dicom檔的指定8個tag列<br>
### params指定參數之定義
1. **\*id(指定索引檔之id欄位)**
```
ex.
localhost:9000/api/raccoon/studies?id=0fff9e61-1a98-40e8-a3d4-3b5756e3a9d4
```

# 【廢棄】對RACCOON做POST請求 & 新增索引檔
## studiesNew｜對空的病徵做新索引檔
```
post localhost:9000/api/raccoon/studiesNew
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：新增的dicom名稱列<br>
### form-data指定參數之定義
> 要以`multipart/form-data`方式傳送，而不是`application/json`
1. **\*dicomFiles(要上傳的dicom檔陣列)**<br>
2. **\*id(索引檔的resource_id)**<br>
3. description(索引檔的敘述)<br>
4. **\*indexName(索引檔的title)**<br>
  > 請直接回傳resources中的name欄位
```
ex.
localhost:9000/api/raccoon/studiesNew
```

## studiesAppend｜對既有的病徵追加影像
```
post localhost:9000/api/raccoon/studiesAppend
```
### (必要)Header參數
```
Authorization
```
正常頁面響應：追加的dicom名稱列<br>
### form-data指定參數之定義
> 要以`multipart/form-data`方式傳送，而不是`application/json`
1. **\*dicomFile(要上傳的dicom檔陣列)**<br>
2. **\*id(索引檔的resource_id)**<br>
3. description(索引檔的敘述)<br>
```
ex.
localhost:9000/api/raccoon/studiesAppend
```



# 對RACCOON做DELETE請求 & 刪除索引檔影像

## studiesDelete｜對既有的病徵刪除影像
```
delete localhost:9000/api/raccoon/studiesDelete
```
### (必要)Header參數
正常頁面響應：
```
{
  success: true,
  deletedDICOM: 陣列
}
```
### json指定參數之定義
> 要以`application/json`方式傳送
1. **\*indexID(索引檔的resource_id)**<br>
2. **\*StudyInstanceUID(要刪除的影像StudyInstanceUID)**<br>
3. description(索引檔的敘述)<br>
```
ex.
localhost:9000/api/raccoon/studiesDelete
```