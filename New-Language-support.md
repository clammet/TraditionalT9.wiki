Note to self (and anyone else)

To support a new language one needs to:
* Modify [CharMap.java](/Clam-/TraditionalT9/blob/master/src/org/nyanya/android/traditionalt9/CharMap.java)
 * New Map needs to be created with the characters to be encountered in `addWord` or in the user dictionary when loaded.
 * New character array needs to be added for characters that are to cycle on each number press.
 * New array needs to be made to tell where the capital letters start in that array.
* modify [LangHelper.java](/Clam-/TraditionalT9/blob/master/src/org/nyanya/android/traditionalt9/LangHelper.java)
 * Add new entry in `ICONMAP`
 * Define lang constant e.g. `int EN = 0;` (This isn't used but will help in knowing what languages are at what index at a quick peek, and may be used later or in testing.) The value should be identical to the value in `pref_lang_values` in strings.xml
 * Add the LangCode of the language in the `LANGS` String array
* Add translations for [arrays.xml](/Clam-/TraditionalT9/blob/master/res/values/arrays.xml) and [strings.xml](/Clam-/TraditionalT9/blob/master/res/values/strings.xml) (AndroidStudio has a cute/nice Translation Editor which might be handy)
  * When editing arrays.xml, new language should be added in `pref_lang_titles` for all existing languages, and assigned a new value in `pref_lang_values`. New language should be added after existing ones. The `*_values` arrays only need to be edited in the original `values/` directory. Translation files do not need the `*_values` arrays.
  * Also make sure the new language is added to `pref_loaduserdictdesc`
* Find a suitable dictionary and add it to [assets](/Clam-/TraditionalT9/tree/master/assets)
* Finally get translation for [playstore.txt](/Clam-/TraditionalT9/tree/master/store-res/playstore.txt)

That should be it? I hope.