Welcome to the Megacosm-Generator wiki!

1. http://127.0.0.1:8000/
2. http://127.0.0.1:8000/curse
3. http://127.0.0.1:8000/gem
4. http://127.0.0.1:8000/flaw
5. http://127.0.0.1:8000/flag

bad data:
1. mundaneitem.data
2. misfire.data

```
>python reimport_data.py
clearing out old data...
importing stuff.
Traceback (most recent call last):
  File "reimport_data.py", line 26, in <module>
    imp.parse_data_file(filename)
  File "G:\Source\Repos\Megacosm-Generator\importer\__init__.py", line 22, in parse_data_file
    for line in raw_data:
  File "P:\Program Files (x86)\Microsoft Visual Studio\Shared\Python37_64\lib\encodings\cp1252.py", line 23, in decode
    return codecs.charmap_decode(input,self.errors,decoding_table)[0]
UnicodeDecodeError: 'charmap' codec can't decode byte 0x9d in position 392: character maps to <undefined>
```