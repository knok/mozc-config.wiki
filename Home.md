# mozc-dictを最近の(2.23.2815.102)mozcで動かせるようにしたい

## POSMapの構造が変わっている

## ユーザー辞書構造が変わっている
```
  typedef
  user_dictionary::UserDictionaryStorage::UserDictionary::Entry
  UserDictionaryEntry;
```

この定義は変わらない

詳細はprotocolbufによって定義(生成)されている

### set_pos (mozc_dic_main.cc line 81)

古いmozcでのみ定義(protobuf)

* posは文字列として定義

新しいmozc:
```
  typedef UserDictionary_PosType PosType;
  static const PosType NOUN =
    UserDictionary_PosType_NOUN;
(以下略)
```

PosType型で扱うよう変更がなされている

user_dictionary_storace.ccより
```
  const UserDictionary &dic = dictionaries(index);
  for (size_t i = 0; i < dic.entries_size(); ++i) {
    const UserDictionaryEntry &entry = dic.entries(i);
    ofs << entry.key() << "\t" << entry.value() << "\t"
        << UserDictionaryUtil::GetStringPosType(entry.pos()) << "\t"
        << entry.comment() << std::endl;
  }
```

PosTypeから文字列に戻すメソッドGetStringPosType()が存在する

