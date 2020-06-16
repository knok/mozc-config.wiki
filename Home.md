# mozc-dictを最近の(2.23.2815.102)mozcで動かせるようにしたい

## POSMapの構造が変わっている

## ユーザー辞書構造が変わっている
```
  typedef
  user_dictionary::UserDictionaryStorage::UserDictionary::Entry
  UserDictionaryEntry;
```

この定義は変わらない

mozc 2.23ではprotocolbufによって定義(生成)されている
