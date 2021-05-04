1. Make a copy of [myfrlang.py](https://github.com/bohdansok/Face_Recognition/blob/main/myfrlang.py)
2. Module myfrlang.py containes a Python dictionary with all interface elemets:

`lang = {`

    `"eng": {`

        `"dir_load_allimg": ["Select a folder with reference pictures",`

                           `"Attention!", "Can't create working folder %s",`

                           `"Information", "Added %d face(s) from %d  pictures at %s. Saving encodings to file..."],`

        `"dir_load_allimg_sub": ["Select a folder with reference pictures",`

                                `"Attention!", "Can't create working folder %s",`

                                `"Information", "Added %d face(s) from %d  pictures at %s. Saving encodings to file..."],`

`...`


3. All you nedd is to copy `"eng"` key:value section, translate all phrases in place and paste as a new `lang` dictionary key:value. For example, make a "rus" root key and translate all phrases in []:

`"rus": {`

        `"dir_load_allimg": ["Выберите папку со справочными изображениями",`

                           `"Внимание!", "Не могу создать рабочую папку %s",`

                           `"Информация", "Добавлено %d лиц из% d изображений в %s. Сохранение кодировок в файл ... "],`

        `"dir_load_allimg_sub": ["Выбрать папку со справочными изображениями",`

                                `"Внимание!", "Не могу создать рабочую папку %s",`

                                `"Информация", "Добавлено %d лиц из %d изображений в %s. Сохранение кодировок в файл ..."],`


4. Make a copy of [fr_eng.py](https://github.com/bohdansok/Face_Recognition/blob/main/fr_eng.pyw). Find 

`#################################`

`lang = "eng"  # Language selector`

`#################################`


and change 


`#################################`

`lang = "rus"  # Language selector`

`#################################`


5. That's all you need to do.