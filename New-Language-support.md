Note to self (and anyone else)

To support a new language one needs to:
* Modify [CharMap.java](/Clam-/TraditionalT9/blob/master/src/org/nyanya/android/traditionalt9/CharMap.java)
 * New Map needs to be created with the characters to be encountered in `addWord` or in the user dictionary when loaded.
 * New character array needs to be added for characters that are to cycle on each number press.
 * New array needs to be made to tell where the capital letters start in that array.
* modify [LangHelper.java](/Clam-/TraditionalT9/blob/master/src/org/nyanya/android/traditionalt9/LangHelper.java)
 * Add new entry in `ICONMAP`
 * Get Icon descriptions so can get new mode icons made (e.g. "Ab", "En", "12" for English modes)
 * Add new LANGUAGE enum entry e.g. `FR(3,5)` (index, id) Where index is index in arrays like LOCALES, and id is the identifier used in the database and such. The latter should never change unless database update is done.
  * Make sure new id matches [const.xml](/Clam-/TraditionalT9/blob/master/res/values/const.xml)
 * Add the LOCALE of the language in the `LOCALES` Locale array
* Add translations for [arrays.xml](/Clam-/TraditionalT9/blob/master/res/values/arrays.xml) and [strings.xml](/Clam-/TraditionalT9/blob/master/res/values/strings.xml)  in to new files in the appropriate locale folder (e.g. `res/values-de/arrays.xml`.) AndroidStudio has a cute/nice Translation Editor which might be handy.
  * Edit the base `arrays.xml` file to add the new language. (`pref_lang_titles`, `pref_lang_values`)
  * Exclude `translatable="false"` items from the new locale `arrays.xml` file.
  * Also make sure the new language is added to `pref_loaduserdictdesc` (base non-locale `strings.xml`)
* Find a suitable dictionary and add it to [assets](/Clam-/TraditionalT9/tree/master/assets)
* Finally get translation for [playstore.txt](/Clam-/TraditionalT9/tree/master/store-res/playstore.txt)

That should be it? I hope.