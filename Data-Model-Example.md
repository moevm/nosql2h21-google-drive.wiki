# Примеры хранения данных в БД

## Пример документа в коллекции "sessions"

```
{
   "_id" : ObjectId("6187b8de197177b384b037ae")
   "user_id" : test@gmail.com
   "expires" : 12321
}
```

## Пример документа в коллекции "users"

```
{
   "_id" : test@gmail.com
   "authorization_code" : iKiYbUbgYswo_Fr-oQJzISJqnoZwhtNKbbCElGepSyhWJfWVLqsbrNnpLLhSjuKrFsKwJfmsS
   "oauth_access_token" : BUqJw/utPMeAkgjAY_FqljuaWBxyYxy-MKKlWlEvKjicnw/b/KRRWmZJprPbtUsX/Wi_mtrCYDo_DfixNccdtVUbZu_f/OFYxuDiDLb
   "oauth_refresh_token" : 4.28-xkMQkzeOhQjRvYFvRUfsQEnfkbr/UxUaifYaKnmWVSH_nPknOGiMuIa-igeUtHs_ECLAjArKWHtUxuVHinLzVynQejIkHQmbztRTJ/PwWifEHgRSj_HuWMZDgdTeNgPgfSWDAha_ldAzhaUDuVuSMBTzRk-ynswDxKwPVBNu/pzhRGksUoYZBaJtT
   "name" : Ivan Ivanov
   "imported" : false
}
```

## Пример документов в коллекции "file.test@gmail.com"

```
{
   "_id" : 1984
   "google_id" : 1Fjajd5bdlHFLvdkNBVVfs
   "name" : doc
   "type" : 2
   "mime" : application/vnd.google-apps.folder
   "owner" :
         {
            "email" : test@gmail.com
            "name" : Ivan Ivanov
         }
   "shared_with" :
               [
                  {
                     "email" : vasy@gmail.com
                     "name" : Vasy
                  }
               ]
   "size" : 576
   "shared_via_link" : null
   "mtime" : 145231
   "parent" : 1856
   "children" :
            [
               {
                  "file_id" : 1985
                  "name" : dl.pdf
                  "size" : 578
                  "owner" :
                        {
                           "email" : test@gmail.com
                           "name" : Ivan Ivanov
                        }
                  "shared_with" : []
                  "mtime" : 16342
               }
            ]
   "upper_dirs" :
              [
                 {
                    "id" : 1984
                    "name" : /
                 }
              ]
}
```

```
{
   "_id" : 1469
   "google_id" : DLV3jsnoBFLBbcib94Bh
   "name" : lab6.mp4
   "type" : 1
   "mime" : video/mp4
   "owner" :
         {
            "email" : test@gmail.com
            "name" : Ivan Ivanov
         }
   "shared_with" :
               [
                  {
                     "email" : vasy@gmail.com
                     "name" : Vasy
                  }
               ]
   "size" : 1123
   "shared_via_link" : null
   "mtime" : 143651
   "parent" : 1743
   "children" : null
   "upper_dirs" :
              [
                 {
                    "id" :
                    "name" : /
                 }
              ]

}
```
